# Pipeline de Dados de Saúde Suplementar (ANS) — Arquitetura Medallion
 
Pipeline de engenharia de dados ponta a ponta, usando dados públicos e oficiais da [ANS (Agência Nacional de Saúde Suplementar)](https://www.gov.br/ans/), aplicando **arquitetura medallion (Bronze → Silver → Gold)** com **PySpark e Delta Lake**, desenhado para rodar em **Azure Databricks**.
 
## Contexto e motivação
 
O setor de saúde suplementar no Brasil é regulado pela ANS, que disponibiliza dados financeiros trimestrais de todas as operadoras de planos de saúde ativas no país. Este projeto constrói um pipeline que transforma esses dados brutos em uma métrica de negócio central do setor: a **sinistralidade** (relação entre despesa assistencial e receita), usada por operadoras, corretoras e áreas de risco/auditoria para avaliar a saúde financeira de cada operadora.
 
## Stack técnica
 
- **Processamento:** PySpark + Delta Lake
- **Arquitetura de dados:** Medallion (Bronze / Silver / Gold)
- **Ambiente de desenvolvimento/POC:** Google Colab (ambiente sem necessidade de instalação local)
- **Arquitetura de produção desenhada para:** Azure Databricks, Azure Data Lake Storage Gen2, Azure Data Factory, Power BI
- **Fonte de dados:** [Portal de Dados Abertos da ANS](https://dadosabertos.ans.gov.br)
## Arquitetura
 
```mermaid
flowchart LR
    subgraph Fonte
        A[Portal de Dados Abertos ANS<br/>Demonstrações Contábeis + Cadastro de Operadoras]
    end
 
    subgraph Ingestao["Ingestão"]
        B[Azure Data Factory<br/>Pipeline agendado trimestral]
    end
 
    subgraph Storage["Azure Data Lake Storage Gen2"]
        C1[(Bronze<br/>dados brutos)]
        C2[(Silver<br/>dados tratados)]
        C3[(Gold<br/>métricas de negócio)]
    end
 
    subgraph Processamento
        D[Azure Databricks<br/>Jobs + Workflows]
    end
 
    subgraph Consumo
        E[Power BI<br/>Dashboard de Sinistralidade]
    end
 
    A --> B --> C1
    C1 --> D --> C2
    C2 --> D --> C3
    C3 --> E
```
 
## Camadas do pipeline
 
| Camada | Conteúdo | Transformações |
|---|---|---|
| **Bronze** | Dados brutos da ANS (contábeis + cadastro de operadoras) | Nenhuma, ingestão direta em Delta |
| **Silver** | Dados tratados e tipados | Conversão de tipos, remoção de duplicados/nulos, padronização |
| **Gold** | Métricas de sinistralidade por operadora e por UF | Agregações, cálculo de sinistralidade, join com dimensão de operadoras |
 
## Métrica de negócio: Sinistralidade
 
```
Sinistralidade = Despesa Assistencial (contas 411.x) / Receita de Contraprestações (contas 311.x)
```
 
Quanto maior a sinistralidade, maior o risco financeiro da operadora, é a métrica de risco mais usada no setor de saúde suplementar.
 
## Como rodar
 
1. Abra o notebook `pipeline_sinistralidade_ans.ipynb` no [Google Colab](https://colab.research.google.com/) (Arquivo → Fazer upload de notebook)
2. Execute as células em ordem (Ambiente de execução → Executar tudo)
3. Nenhuma instalação local é necessária, tudo roda no navegador
## Estrutura do repositório
 
```
├── pipeline_sinistralidade_ans.ipynb   # Notebook completo (Bronze → Silver → Gold)
├── README.md                            # Este arquivo
```
 
## Autora
 
**Suami Evelin Rocha de Medeiros**
[LinkedIn](https://linkedin.com/in/surocham) · [GitHub](https://github.com/surocham) · [Portfólio](https://surocham.github.io) · [Substack — Falando sobre Dados](https://suamirocham.substack.com)
