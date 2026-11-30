# MATTE & GLOW — Sistema de Análise de Vendas

## Sobre o projeto

O MATTE & GLOW é um projeto desenvolvido em Python com o objetivo de analisar dados de vendas de uma empresa do segmento de cosméticos.

O sistema realiza o processamento dos registros de vendas e gera um relatório com informações sobre faturamento, quantidade de produtos vendidos e desempenho em relação à meta estabelecida.

O projeto utiliza arquivos CSV e JSON para armazenar os dados e as configurações da empresa.

## Arquivos do projeto

- **vendas.csv:** contém os registros de vendas, com data, produto, quantidade e preço unitário.
- **configuracao.json:** armazena as informações da empresa, o período analisado, a meta de faturamento e o orçamento previsto para despesas.
- **Arquivo Python (.py):** contém o código responsável por ler os arquivos, processar os dados e apresentar o relatório de vendas.

## Funcionalidades

O programa apresenta as seguintes funcionalidades:

- Identificação do número total de registros de vendas.
- Cálculo da quantidade total de unidades vendidas.
- Cálculo do faturamento total da empresa.
- Cálculo da média de faturamento por registro de venda.
- Identificação do produto mais vendido.
- Apresentação da quantidade vendida e do faturamento de cada produto.
- Comparação do faturamento total com a meta estabelecida.
- Indicação se a meta de faturamento foi atingida ou não.
- Apresentação do orçamento previsto para despesas.

## Configurações da empresa

As informações utilizadas no projeto estão definidas no arquivo `configuracao.json`:

- **Empresa:** MATTE & GLOW
- **Período analisado:** Outubro de 2026
- **Meta de faturamento:** R$ 2.500,00
- **Orçamento de despesas:** R$ 1.500,00

## Tecnologias utilizadas

- **Python:** linguagem utilizada para desenvolver o sistema e realizar os cálculos.
- **CSV:** formato utilizado para armazenar os registros de vendas.
- **JSON:** formato utilizado para armazenar as configurações da empresa.

## Como executar o projeto

1. Baixe ou clone o repositório do GitHub.
2. Certifique-se de que o Python esteja instalado no computador.
3. Mantenha os arquivos `vendas.csv`, `configuracao.json` e o arquivo Python na mesma pasta.
4. Execute o arquivo principal do projeto pelo terminal:

```bash
python main.py
```

*Caso o arquivo Python tenha outro nome, substitua `main.py` pelo nome correto.*

## Resultado esperado

Ao executar o programa, será apresentado um relatório geral de vendas no terminal, contendo os indicadores calculados, o desempenho individual dos produtos e a comparação do faturamento com a meta estabelecida.

## Objetivo acadêmico

Este projeto foi desenvolvido como atividade acadêmica, com o objetivo de aplicar conhecimentos de programação em Python, manipulação de arquivos, estruturas condicionais, laços de repetição, dicionários, funções e análise de dados.

---

**MATTE & GLOW — Análise de vendas | Outubro de 2026**
