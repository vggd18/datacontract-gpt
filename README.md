# DataContract-GPT

Extração Automática de Data Contracts Formais a partir de Descrições Textuais usando LLMs

## Sobre o Projeto

Extensão do pipeline proposto em [Babaalla et al., 2025](https://ieeexplore.ieee.org/document/11184520) aplicada ao domínio de Data Contracts em arquiteturas Data Mesh. O projeto investiga como LLMs podem automatizar a geração de especificações formais de contratos de dados a partir de descrições textuais, utilizando uma DSL intermediária para garantir estrutura, rastreabilidade e verificabilidade do output.

Desenvolvido como projeto da disciplina Tópicos Avançados em Engenharia de Software (CIn/UFPE) e em alinhamento com o Trabalho de Conclusão de Curso em andamento.

## Escopo

### O que será feito

- Adaptação do pipeline MDA/DSL/LLM para o domínio de Data Contracts
- Design de uma DSL mínima para representar elementos essenciais de um Data Contract (schema, qualidade, SLA, ownership)
- Implementação de um agente extrator via LLM que produza output na DSL definida
- Validação do output contra Data Contracts reais do padrão ODCS/Bitol
- Documentação de vantagens e limitações da abordagem

### O que não está no escopo

- Treinamento de modelos próprios
- Implementação de interface gráfica
- Suporte a múltiplos tipos de diagrama
- Estudo com usuários

## Conexão com o Artigo Base

| Artigo Original (Babaalla et al., 2025) | Este Projeto |
|---|---|
| Texto → UML | Texto → Data Contract |
| DSL intermediária para UML | DSL intermediária para Data Contract |
| Geração de código Python | Geração de spec ODCS/Bitol |
| Validação sintática da DSL | Validação contra padrão aberto |

## Reprodutibilidade

Os experimentos são reproduzíveis via API (OpenAI ou Anthropic). Nenhum treinamento de modelo é necessário.

## Autor

Vitor Dias — CIn/UFPE
