# Pipeline de atendimentos Alumax no Databricks

Pipeline de dados em PySpark e Delta Lake que transforma arquivos brutos de atendimento ao cliente em um modelo estrela pronto para análise, seguindo a arquitetura medalhão.

**Status:** em desenvolvimento. Bronze, Silver e Gold prontas em ambiente de desenvolvimento.

## O problema

A Alumax, empresa fictícia, atende clientes por quatro canais: WhatsApp, telefone, e-mail e chat do site. Os atendimentos chegam em arquivos CSV, e os detalhes de cada canal vêm em um JSON dentro de uma única coluna, com campos diferentes para cada um.

O pipeline organiza esses dados para responder perguntas como:

- Qual é o volume de atendimentos por canal?
- Como a nota de satisfação varia entre os canais?
- Qual é o perfil dos clientes atendidos em cada canal?

## Arquitetura

```mermaid
flowchart LR
    A[Arquivos CSV<br/>Volume landing] --> B[Bronze<br/>dado bruto]
    B --> C[Silver<br/>limpo e validado]
    B -.-> D[Quarentena<br/>linhas rejeitadas]
    C --> E[Gold<br/>fato e dimensão]
```

| Camada | O que faz | Tabelas |
|---|---|---|
| **Bronze** | Guarda o dado como chegou, todo em texto, com data da ingestão e arquivo de origem | `atendimentos`, `clientes` |
| **Silver** | Abre o JSON em colunas, converte tipos, padroniza textos, valida e remove repetidos | `atendimentos`, `atendimentos_quarentena`, `clientes` |
| **Gold** | Aplica as regras de negócio e organiza o modelo estrela | `fato_atendimentos`, `dim_clientes` |

### Modelo da Gold

```mermaid
erDiagram
    dim_clientes ||--o{ fato_atendimentos : "cliente_id"
    dim_clientes {
        string cliente_id
        int idade
        string faixa_etaria
        string estado_residencia
        string uf
        int qtd_produtos_adquiridos
        string categoria_fidelidade
    }
    fato_atendimentos {
        string id_interacao
        string cliente_id
        string canal
        string departamento
        string status
        timestamp data_hora
        int satisfacao_pre_atendimento
        string whatsapp_tipo_atendimento
        string whatsapp_ddd
    }
```

O diagrama mostra as colunas principais. A fato também tem as métricas de cada canal, como duração da chamada e tempo da primeira resposta por e-mail.

## Desafios do projeto

### Um JSON diferente para cada canal

Os detalhes do atendimento chegam em uma única coluna, em formato JSON, e cada canal preenche campos diferentes. Criei um schema com todos os campos, cada um com o seu tipo, e extraí os dados com `from_json`. O que não pertence ao canal fica nulo.

### Rodar de novo sem duplicar

Se a carga usasse `append`, rodar o notebook duas vezes duplicaria os registros. Com o `MERGE`, se o atendimento já existe, ele é atualizado. Se não existe, é incluído. Testei rodando duas vezes: na primeira, 1.000 linhas inseridas. Na segunda, 1.000 atualizadas e nenhuma nova.

### Não apagar a linha com erro

Uma linha com problema pode ser importante ou ter só um erro de digitação. Por isso ela não é apagada: vai para uma tabela de quarentena, com o motivo. Um exemplo é um atendimento que chega sem cliente.

## Outras decisões

- **Catálogo como parâmetro:** o mesmo notebook roda em qualquer ambiente.
- **Bronze toda em texto:** o dado é guardado como chegou, e a conversão fica na Silver.
- **Fato e dimensão na Gold:** se o cadastro de um cliente muda, só uma linha é alterada.
- **Dados pessoais param na Silver:** número de telefone, IP e protocolo não chegam à análise.

## Regras da quarentena

Um atendimento é separado quando:

1. O `id_interacao` está vazio
2. O `cliente_id` está vazio
3. O canal está vazio
4. O canal não é `chat_site`, `telefone`, `whatsapp` ou `email`
5. A data não é válida
6. O JSON não pode ser lido

Cada notebook termina comparando a contagem da origem com a do destino. Na Gold, também verifico se todo atendimento tem um cliente cadastrado.

**Última execução em desenvolvimento**

| Tabela | Linhas |
|---|---|
| `bronze.atendimentos` | 1.000 |
| `silver.atendimentos` | 1.000 |
| `silver.atendimentos_quarentena` | 0 |
| `gold.fato_atendimentos` | 1.000 |
| `gold.dim_clientes` | 941 |

## Estrutura do repositório

```
databricks-pipeline-alumax/
├── notebooks/
│   ├── 01_bronze_atendimentos.ipynb
│   ├── 01_bronze_clientes.ipynb
│   ├── 02_silver_atendimentos.ipynb
│   ├── 02_silver_clientes.ipynb
│   ├── 03_gold_dim_clientes.ipynb
│   └── 03_gold_fato_atendimentos.ipynb
├── LICENSE
└── README.md
```

O número no nome indica a camada e a ordem de execução.

## Como executar

Funciona no Databricks Free Edition, com compute Serverless.

1. Crie o catálogo `alumax_dev`, o esquema `bronze` e, dentro dele, o Volume gerenciado `landing`.
2. Baixe os arquivos `atendimentos_alumax.csv` (pasta `aula_2`) e `tb_info_clientes.csv` (pasta `aula_3`) do [repositório do curso](https://github.com/joaomh/6752-alura-Databricks-desenvolvendo-um-pipeline-completo-de-dados).
3. Envie o primeiro para `landing/input` e o segundo para `landing/clientes`.
4. Clone este repositório em uma pasta Git do Databricks.
5. Execute os notebooks na ordem dos números. Na Gold, rode a `dim_clientes` antes da `fato_atendimentos`.

Os esquemas `silver` e `gold` são criados pelos próprios notebooks. Para usar outro catálogo, altere o parâmetro `catalogo` no topo de cada um.

## Próximos passos

- [ ] Carga incremental de arquivos com Auto Loader
- [ ] Ambiente de produção (`alumax_prd`)
- [ ] Job com as tarefas encadeadas
- [ ] Gatilho por chegada de arquivo e alerta por e-mail
- [ ] Análise dos canais de atendimento

## Origem do projeto

O cenário e os dados fictícios vêm do curso [Databricks: pipelines de dados com PySpark e Delta Lake](https://cursos.alura.com.br/course/databricks-pipeline-dados-pyspark-delta-lake), da Alura. A partir dele, acrescentei o catálogo como parâmetro, a quarentena, a carga com `MERGE` e a modelagem em fato e dimensão.