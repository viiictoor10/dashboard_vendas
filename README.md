# 📊 Dashboard de Vendas com Python

Análise exploratória de dados de vendas a partir de uma planilha Excel, com geração automática de um dashboard visual usando Python, pandas e matplotlib.

## 🎯 Objetivo

Transformar uma base bruta de vendas em informações que apoiem decisões, respondendo perguntas como:

- Quanto a empresa faturou no período e qual o ticket médio?
- Como a receita evolui mês a mês?
- Quais categorias de produto mais vendem?
- Quem são os melhores vendedores?

## 🖼️ Resultado

![Dashboard](saida/dashboard.png)

## 💡 Principais insights

> Preencha depois de rodar o dashboard, com números reais do seu resultado.

- A categoria **[nome]** concentra **[X]%** da receita total.
- O mês de **[mês]** teve o maior faturamento, com **R$ [valor]**.
- O vendedor **[nome]** lidera, com **[X]%** acima da média da equipe.
- O ticket médio foi de **R$ [valor]**.

## 🛠️ Tecnologias

- Python 3
- pandas (leitura, limpeza e agregação dos dados)
- matplotlib (visualização)
- openpyxl (leitura de arquivos Excel)

## 🔄 Etapas do projeto

1. **Leitura:** importação da planilha Excel com `pandas.read_excel`.
2. **Limpeza:** padronização de colunas, conversão de datas, remoção de nulos e duplicados.
3. **Análise:** cálculo de KPIs e agrupamentos por mês, categoria e vendedor.
4. **Visualização:** dashboard com 4 painéis, salvo em `saida/dashboard.png`.

## ▶️ Como executar

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/dashboard-vendas.git
cd dashboard-vendas

# 2. Instale as
