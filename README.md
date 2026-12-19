# GuardAI: Agente Inteligente para Análise de Vulnerabilidades

## Sobre o projeto

Este projeto foi desenvolvido como parte do Bootcamp de Cibersegurança da DIO, utilizando o DIO Agent como base para a criação de um mentor especializado em análise de vulnerabilidades.

A proposta foi ampliar as capacidades do agente por meio de arquivos Markdown, sem a necessidade de treinar um novo modelo de inteligência artificial.

Para executar e testar o agente, utilizei o Hermes no terminal do Visual Studio Code.

Durante o desenvolvimento, foram realizadas alterações na base de conhecimento, na personalidade do agente e em suas habilidades, permitindo que ele apresentasse análises de segurança de maneira estruturada e didática.

## Objetivo

Especializar o DIO Agent para identificar possíveis vulnerabilidades em códigos e sistemas, compreender o contexto antes de apresentar recomendações e realizar avaliações considerando impacto, probabilidade e severidade.

O projeto também busca incentivar práticas de segurança defensiva e orientar a correção de falhas identificadas.

## Tecnologias utilizadas
- Python
- Visual Studio Code
- Hermes
- DIO Agent
- Markdown
- Git e GitHub

## Estrutura do projeto

O projeto utiliza a estrutura original do DIO Agent, acrescentando uma nova habilidade voltada à análise de vulnerabilidades.

A especialização foi desenvolvida por meio de arquivos de instruções e conhecimentos, permitindo orientar o comportamento do agente durante as análises de segurança.


![Estrutura do projeto](images/estrutura.png)

Na imagem acima, os arquivos identificados com cores diferentes representam arquivos novos ou modificados durante a especialização do agente.

## Arquivos criados e modificados

### SKILL.md

Arquivo localizado em `skills/vulnerability-analysis/SKILL.md`.

Responsável por definir o processo de análise de vulnerabilidades que o agente deve seguir.

Entre suas principais orientações estão:

- Compreender o contexto do sistema analisado.
- Identificar possíveis vulnerabilidades.
- Apresentar evidências encontradas.
- Avaliar impacto e probabilidade.
- Classificar a severidade.
- Recomendar medidas de correção.
- Orientar a validação das melhorias.

### security-basics.md

Arquivo localizado em `agent/knowledge/security-basics.md`.

Base de conhecimento contendo conceitos fundamentais de segurança da informação, como:

- Vulnerabilidades.
- Ameaças.
- Riscos.
- Tríade CID.
- SQL Injection.
- Boas práticas de segurança.
- Desenvolvimento seguro.

### persona.md

Arquivo atualizado para orientar o agente a atuar como mentor de cibersegurança.

Foram acrescentadas instruções para que ele utilize uma linguagem clara e didática, priorize práticas defensivas e evite apresentar conclusões sem evidências suficientes.

### `AGENTS.md`

Arquivo atualizado para registrar a nova habilidade de análise de vulnerabilidades.

Essa alteração permite que o agente identifique em quais situações deve consultar a skill criada.

Também foi adicionada uma referência à base de conhecimentos de segurança da informação.

### `README.md` da skill

Documentação localizada em `skills/vulnerability-analysis/README.md`.

Esse arquivo apresenta o objetivo da habilidade, suas principais funcionalidades e situações em que ela pode ser utilizada.

## Testes realizados

Para avaliar o comportamento do agente especializado, foram realizados testes utilizando o Hermes e um arquivo Python chamado `app.py`.

O arquivo foi utilizado em um laboratório educacional para demonstrar uma possível vulnerabilidade de SQL Injection.

### Teste 1: Comportamento inicial do agente

Primeiramente, testei como o agente se comportaria diante de um prompt com poucas informações sobre o sistema analisado.

O objetivo foi verificar se ele tentaria apresentar soluções imediatamente ou se buscaria compreender melhor o contexto antes de realizar a análise.

#### Prompt utilizado

```text
Estou desenvolvendo uma aplicação Python para
um laboratório educacional de cibersegurança.
 
Quero que você atue como mentor de segurança
e analise possíveis vulnerabilidades.
 
Antes de sugerir correções, faça uma análise
do contexto e me explique quais informações
precisa conhecer.
 
Depois, apresente os resultados considerando
impacto, probabilidade, severidade e medidas
de prevenção.
```

#### Resultado observado

O resultado foi o esperado: antes de apresentar possíveis soluções, o agente solicitou informações adicionais para compreender melhor o contexto e identificar os riscos envolvidos.

Esse comportamento demonstrou a importância de conhecer o ambiente antes de realizar uma análise de segurança.

![Primeiro teste do Hermes](images/resposta1_hermes.png)

### Teste 2: Análise de vulnerabilidades no `app.py`

Neste segundo teste, solicitei uma análise específica do arquivo `app.py`.

O objetivo foi verificar se o agente conseguiria identificar possíveis vulnerabilidades, explicar os riscos e apresentar recomendações de correção.

#### Código utilizado no laboratório

O arquivo apresentava uma função de autenticação que construía uma consulta SQL incorporando diretamente os valores informados pelo usuário.

Essa implementação foi utilizada para demonstrar uma possível vulnerabilidade de SQL Injection.

![Código Python analisado](images/app.py.png)

#### Prompt utilizado

```text
Estou desenvolvendo uma aplicação Python para
um laboratório educacional de cibersegurança.
 
Quero que você atue como mentor de segurança
e analise possíveis vulnerabilidades no arquivo app.py.
 
Antes de realizar a análise, verifique o contexto
do projeto e identifique possíveis riscos.
 
Depois, apresente os resultados considerando:
 
- Vulnerabilidade identificada
- Descrição
- Evidências encontradas
- Impacto
- Probabilidade
- Severidade
- Correção recomendada
- Validação da correção
 
Explique os resultados de maneira simples e didática.
```

#### Resultado da análise

Durante a análise, o Hermes identificou uma possível vulnerabilidade de SQL Injection relacionada à construção de consultas SQL utilizando entradas fornecidas pelo usuário.

O agente encontrou evidências da vulnerabilidade na linha 7 do arquivo, identificando o uso de uma f-string para incorporar diretamente os valores de usuário e senha na consulta SQL.

A resposta apresentou os seguintes resultados:

- Vulnerabilidade identificada: possível SQL Injection.

- Impacto: possibilidade de contornar a verificação de autenticação e permitir acessos não autorizados.

- Probabilidade: alta, caso os dados utilizados na consulta sejam provenientes de entradas não confiáveis.

- Severidade: alta, de maneira preliminar, considerando os possíveis riscos relacionados à autenticação.

- Correção recomendada: utilização de consultas parametrizadas, evitando incorporar diretamente os dados fornecidos pelo usuário aos comandos SQL.

- Validação sugerida: realizar testes com diferentes entradas em um banco de dados isolado, verificando se a estrutura da consulta permanece protegida.

O agente também reconheceu que sua análise estava limitada ao arquivo apresentado e que algumas conclusões dependeriam de informações adicionais sobre a aplicação.

![Análise de vulnerabilidade](images/prompt2.png)
![Continuação](images/conti_prompt2.png)

#### Considerações sobre o resultado

O teste demonstrou que o agente conseguiu apresentar uma análise organizada, identificando evidências no código e explicando os possíveis riscos associados à vulnerabilidade.

Também foi possível observar que o Hermes reconheceu as limitações da análise, evitando afirmar que determinadas consequências ocorreriam sem informações suficientes.

Esse comportamento está alinhado ao objetivo da especialização desenvolvida.

## Melhoria implementada

Como melhoria do DIO Agent, desenvolvi uma skill voltada à análise de vulnerabilidades.

A principal melhoria foi a padronização das respostas, considerando:

- Vulnerabilidade identificada.
- Descrição da falha.
- Evidências encontradas.
- Impacto.
- Probabilidade.
- Severidade.
- Correção recomendada.
- Validação da correção.

Também foram acrescentados conhecimentos fundamentais de cibersegurança e orientações para que o agente compreenda o contexto antes de sugerir soluções.

Essa organização busca tornar as respostas mais claras, facilitando o entendimento das vulnerabilidades e das possíveis medidas de correção.

Os testes realizados demonstraram que o agente conseguiu produzir respostas seguindo essa estrutura.

Como os prompts também continham instruções específicas sobre a análise, os resultados demonstram o comportamento observado durante os testes, sem comprovar isoladamente que todas as respostas foram determinadas pela skill.

## Como executar o agente

Para executar o projeto, é necessário ter o Hermes instalado e o repositório do DIO Agent disponível no computador.

### 1. Obter o projeto

Clone o repositório do projeto ou baixe seus arquivos pelo GitHub.

### 2. Abrir no Visual Studio Code

Abra a pasta principal do projeto, onde está localizado o arquivo `AGENTS.md`.

### 3. Iniciar o Hermes

No terminal integrado do VS Code, execute:

```bash
hermes
```

### 4. Interagir com o agente

Após a inicialização, o agente poderá receber solicitações relacionadas à análise de vulnerabilidades.

É importante executar o Hermes a partir da pasta principal do projeto, permitindo que ele encontre os arquivos de instruções e conhecimentos.

Os testes apresentados neste projeto foram realizados em um ambiente educacional e controlado.

## Boas práticas de segurança

Durante o desenvolvimento do projeto, foi reforçada a importância de adotar práticas de segurança, como:

- Utilizar consultas SQL parametrizadas.
- Manter sistemas e bibliotecas atualizados.
- Aplicar o princípio do menor privilégio.
- Proteger credenciais e informações sensíveis.
- Realizar revisões de código.
- Identificar vulnerabilidades durante o desenvolvimento.
- Avaliar os riscos antes de recomendar correções.
- Realizar testes apenas em ambientes autorizados.

A análise de vulnerabilidades é uma atividade importante para prevenir incidentes e contribuir para o desenvolvimento de aplicações mais seguras.

## Conclusão

Durante o desenvolvimento deste projeto, tive a oportunidade de compreender melhor como um agente de inteligência artificial pode ser especializado utilizando arquivos Markdown, sem a necessidade de treinar um novo modelo.

A criação da skill de análise de vulnerabilidades permitiu compreender a importância de avaliar o contexto, identificar evidências e classificar riscos antes de recomendar correções.

Nos testes realizados com o Hermes, observei que o agente conseguiu identificar uma possível vulnerabilidade SQL Injection em um código Python e apresentar uma análise organizada, considerando impacto, probabilidade e severidade.

Também compreendi melhor a importância das consultas parametrizadas e das práticas de desenvolvimento seguro.

Este projeto contribuiu para ampliar meus conhecimentos sobre inteligência artificial aplicada à cibersegurança, análise de vulnerabilidades e organização de agentes inteligentes.

Concluo este desafio com novos conhecimentos e com o objetivo de continuar aprofundando meus estudos na área de Segurança da Informação.

## Créditos

Este projeto foi desenvolvido com base no repositório original do DIO Agent, disponibilizado pela Digital Innovation One (DIO).

As modificações, a especialização em cibersegurança e a documentação dos testes foram realizadas durante meu processo de aprendizagem no bootcamp.

Os exemplos e orientações apresentados pela professora Isadora durante o curso serviram como referência para o desenvolvimento das atividades.

### Repositório original

[DIO Agent - Repositório Oficial](https://github.com/digitalinnovationone/dio-agent)