# Datasets do experimento

Cópia dos três datasets usados no experimento, em um único repositório: `BEWT/`, `E2EDev/` e `E2EGit/`. BEWT e E2EDev foram clonados em 19/11/2026; o commit de cada um fica registrado abaixo para que o mesmo estado possa ser reproduzido. Os arquivos foram incluídos sem o histórico Git original (basta clonar a origem no commit indicado para recuperá-lo).

| Dataset | Origem | Versão usada | Tamanho local | Papel no estudo |
|---|---|---|---|---|
| BEWT | https://github.com/OlianasD/BEWT | commit `0501249ff3e9a5ea83a06155cd2971dc36197056` (29/04/2026) | 141 MB | Base principal |
| E2EDev | https://github.com/SCUNLP/E2EDev | commit `d280dd144fbff30c237af26c1a76948e2f8857fa` (16/10/2025) | 88 MB | Alternativa |
| E2EGit | https://zenodo.org/records/14988988 | registro do Zenodo de 09/03/2024; baixado em 06/12/2026 | 2,4 GB (`E2EGit.db`), **não incluído** neste repositório (o GitHub recusa arquivos acima de 100 MB); `E2EGit/` tem 2,2 MB | Apoio (justifica a escolha dos frameworks) |

## BEWT

- **Citação:** Olianas, Leotta, Ricca. *BEWT: Extended Benchmarking for End-to-End Web Testing*. Journal of Systems and Software, 2026. https://doi.org/10.1016/j.jss.2026.112849
- **Aplicações:** 8 (Bludit, Claroline, Expresscart, Joomla, Kanboard, MantisBT, Mediawiki, Prestashop).
- **Suítes de teste:** 36 segundo o README do repositório, em Java (Selenium WebDriver 4.35.0 + JUnit), executadas com Maven no Chrome 127. A cópia local tem 33 projetos Maven (`pom.xml`).
- **Testes (`@Test`):** 398 somando os 12 projetos `baseline/` (Bludit, Joomla, MantisBT e Prestashop têm duas versões da aplicação cada).
- **Cenários em Gherkin:** 257 arquivos `.feature`, cada um com um cenário, na pasta `<app>/gherkin/` (no Bludit, em `gherkin/bludit-3.13.1/`). Os cenários são concretos: citam rótulos da interface e valores a digitar. Como dependem da interface, devem ser executados na versão da aplicação que descrevem.

| Aplicação | Cenários |
|---|---|
| Bludit | 23 |
| Claroline | 40 |
| Expresscart | 31 |
| Joomla | 35 |
| Kanboard | 30 |
| MantisBT | 38 |
| Mediawiki | 27 |
| Prestashop | 33 |

- **Como subir cada aplicação:** um container Docker, com instruções em `<app>/README.md`. Exemplo: `docker run -d --name kanboard -p 8080:80 -t kanboard/kanboard:v1.2.15`.
- **Atenção à ordem dos testes:** os testes dependem uns dos outros e precisam rodar na ordem de `TestSuite.java`. Antes de cada nova execução, o container (e, em algumas aplicações, os volumes) precisa ser destruído e recriado.
- **Suítes que não compilam (problemas do próprio repositório):** `claroline/full_xpath` (importa `com.github.paolobd.gamegui`, que não está no `pom.xml`) e `mediawiki/full_xpath` (chamada a `implicitlyWait` incompatível com o Selenium 4.35.0 declarado). As outras 31 compilam.

## E2EDev

- **Citação:** Liu et al. *E2EDev: Benchmarking Large Language Models in End-to-End Software Development Task*. ACL 2026. arXiv:2510.14509
- **Conteúdo:** 46 projetos web estáticos (HTML/CSS/JS), 244 requisitos e 703 testes, em `E2EDev_data/<projeto>/`. Também há `E2EDev_data.csv` e `E2EDev_data.jsonl` com os dados em tabela.
  - `source_projcet/`: código da aplicação (o nome da pasta tem esse erro de grafia no repositório).
  - `requirment_with_tests.json`: requisitos com cenários em Gherkin e os steps em Python.
  - `prompt.txt`: os requisitos reunidos em um prompt.
- **Ferramentas dos testes:** Behave + Selenium (ChromeDriver), executados por `run_behave_test.py`. Os steps chamam `webdriver.Chrome()` sem opções.
- **Qualidade do gabarito:** executados contra o código de referência do próprio dataset, 615 dos 703 testes passam (87,5%); 21 dos 46 projetos passam em todos. Os casos que falham ou oscilam precisam ser tratados antes de usar o dataset como oráculo.
- **Também no Hugging Face:** https://huggingface.co/datasets/GuanZhiZhao/E2EDev

## E2EGit

- **Citação:** Di Meglio et al. *E2EGit: A Dataset of End-to-End Web Tests in Open Source Projects*. MSR 2025 (Data Showcase). https://doi.org/10.5281/zenodo.14988988 (licença CC-BY 4.0)
- **Conteúdo:** 472 repositórios do GitHub com testes E2E web reais: 8.601 arquivos de teste e 43.670 testes. É um banco SQLite (`E2EGit.db`, 2,4 GB); não contém aplicações executáveis nem descrições em linguagem natural.
- **Tabelas principais:** `gui_testing_repo_details` (uma linha por repositório), `gui_testing_test_details` (uma linha por arquivo de teste, com framework, linguagem e número de testes), `repository` (1,4 milhão de repositórios candidatos) e `non_trivial_repository`.
- **Frameworks (E2E web):**

| Framework | Arquivos | Testes | Repositórios |
|---|---|---|---|
| Selenium | 2.285 | 10.460 | 87 |
| Playwright | 2.779 | 18.187 | 197 |
| Cypress | 3.458 | 14.733 | 187 |
| Puppeteer | 81 | 302 | 20 |

  Cada arquivo conta em um framework (2 arquivos aparecem em mais de um). A soma dos repositórios passa de 472 porque um repositório pode usar mais de um framework.
- **Linguagens:** o Selenium é quase todo em Java (2.175 dos 2.285 arquivos); o Playwright, em TypeScript (2.613 de 2.779); o Cypress, em JavaScript e TypeScript.
- **O que há em `E2EGit/`:** o artigo (`2024_MSR25_DataShowCase_E2ETesting.pdf`), as listas de dependências (`Web{Java,JS,TS,Python}Dependency.txt`) e, em `tabelas/`, quatro tabelas do banco exportadas para CSV: `gui_testing_repo_details` (472 linhas), `gui_testing_test_details` (8.601 linhas), `performance_testing_test_details` (410) e `non_trivial_repository` (14.053). A tabela `repository` (1,4 milhão de linhas) não foi exportada.
- **Banco completo:** `E2EGit.db` (2,4 GB) e `E2EGit.sql` (1,8 GB, dump do mesmo banco) estão no Zenodo (link acima). O `E2EGit.db` foi baixado em 06/12/2026 e teve o MD5 conferido com o publicado.

## Licenças e redistribuição

| Dataset | Licença |
|---|---|
| BEWT | nenhuma declarada no repositório de origem (consultado em 06/12/2026) |
| E2EDev | nenhuma declarada no repositório de origem (consultado em 06/12/2026) |
| E2EGit | CC-BY 4.0 (exige atribuição aos autores) |

Os autores do BEWT e do E2EDev não declaram licença, e os autores não foram consultados sobre esta cópia. Ela é mantida para fins de pesquisa e reprodutibilidade, com os links e os commits de origem acima. Os direitos pertencem aos autores originais; se algum deles pedir a remoção, o material correspondente será retirado.

## Observação de segurança

Os repositórios são código de terceiros. Leia os scripts antes de executar, principalmente os do E2EDev (`run_behave_test.py`, `HITL-MAA/`), que chamam APIs de LLM.
