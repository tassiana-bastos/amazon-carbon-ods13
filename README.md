# Amazônia Legal | ODS 13

Projeto de Bloco — Inteligência Artificial Aplicada
Repositório: https://github.com/tassiana-bastos/amazon-carbon-ods13

Aplicação multipágina desenvolvida em Python e Streamlit para explorar registros de desmatamento da Amazônia Legal provenientes do PRODES/TerraBrasilis, consultar notícias ambientais coletadas da Agência Brasil e interagir com os dados por meio de uma API e de um assistente conversacional com memória.

O projeto reúne dados quantitativos e conteúdo jornalístico em uma interface exploratória. Seu objetivo é facilitar a consulta, a comparação territorial e temporal e a contextualização das informações disponíveis. A aplicação não substitui análises ambientais especializadas nem toma decisões automaticamente.

---

## 1. Objetivo e problema de negócio

A análise do desmatamento na Amazônia Legal exige consultar informações organizadas por Unidade Federativa (UF) e ano e, quando disponíveis, notícias que ajudem a contextualizar acontecimentos ambientais.

O projeto reúne essas informações em um dashboard para que estudantes, pesquisadores, analistas ambientais, equipes de conservação e gestores possam:

- consultar e comparar registros de desmatamento por UF e período;
- explorar notícias ambientais relacionadas à Amazônia;
- visualizar indicadores e conteúdo textual;
- enviar e baixar arquivos CSV, conforme as funcionalidades disponíveis na aplicação;
- consultar os dados por meio da API;
- fazer perguntas em linguagem natural e continuar a conversa sem perder o contexto recente.

A decisão que a aplicação pode apoiar é a identificação de UFs e períodos que merecem investigação ou acompanhamento adicional. A aplicação fornece subsídios para análise humana; não determina ações de fiscalização, investimentos ou políticas públicas.

## 2. Alinhamento ESG e ODS 13

O projeto está alinhado principalmente ao pilar **Environmental (E)** da abordagem ESG, por disponibilizar ferramentas de exploração e monitoramento de dados relacionados ao desmatamento na Amazônia Legal.

Sua contribuição para o **ODS 13 — Ação contra a Mudança Global do Clima** ocorre por meio do acompanhamento de um fenômeno ambiental associado às mudanças climáticas e à conservação dos ecossistemas.

Como contribuição complementar, contempla aspectos de **Governance (G)** ao apresentar indicadores com identificação das fontes, rastreabilidade das notícias e explicitação das limitações dos dados utilizados. Não se afirma uma contribuição mensurada ao pilar Social (S), pois as fontes quantitativas atualmente integradas não permitem avaliar impactos sociais específicos.

Os indicadores explorados incluem:

- área anual registrada por UF, em km²;
- evolução dos valores entre os anos disponíveis;
- variação absoluta e percentual entre períodos comparáveis, quando calculável;
- ranking descritivo por UF;
- quantidade e contexto das notícias processadas.

A base PRODES/TerraBrasilis fornece os dados quantitativos. As notícias da Agência Brasil complementam a interpretação contextual, mas não demonstram causalidade entre acontecimentos jornalísticos e variações do desmatamento.

**Limites:** a aplicação não mede diretamente emissões de gases de efeito estufa, estoque de carbono, carbono irrecuperável ou impactos sociais específicos. Sua contribuição ao ODS 13 é de apoio à informação, exploração e monitoramento, e não de mensuração direta dos resultados climáticos.

## 3. Funcionalidades do dashboard

A navegação principal está organizada nas seguintes áreas:

- **Visão geral:** apresentação do projeto e de seu contexto.
- **Desmatamento:** consulta dos registros PRODES/TerraBrasilis, filtros por UF e intervalo de anos, indicadores, gráficos e tabela.
- **Notícias e contexto:** exploração das notícias ambientais processadas, com recursos de análise textual, estatísticas e nuvem de palavras.
- **Dados e arquivos:** recursos de upload e download de CSV, conforme as validações implementadas.
- **Conversa com os dados:** interface conversacional que envia perguntas à API e apresenta respostas contextualizadas, fontes jornalísticas recuperadas e informações sobre a memória.
- **API e contribuições:** interface para interagir com recursos da API e registrar observações.

A aplicação utiliza recursos de cache e estado de sessão do Streamlit nas funcionalidades em que são necessários.

## 4. Fontes de dados

### 4.1 PRODES/TerraBrasilis — INPE

Arquivo utilizado:

`data/raw/terrabrasilis_legal_amazon_23_08_2026_1787514448882.csv`

Campos utilizados:

- `year`: ano do registro;
- `area km²`: valor de área em quilômetros quadrados;
- `uf`: Unidade Federativa.

A API lê o CSV separado por ponto e vírgula e normaliza valores numéricos no padrão brasileiro. Os registros são utilizados nos indicadores, filtros, gráficos, consultas da API e fatos quantitativos fornecidos ao assistente conversacional.

Fonte: [TerraBrasilis — Dashboard de desmatamento da Amazônia Legal](https://terrabrasilis.dpi.inpe.br/app/dashboard/deforestation/biomes/legal_amazon/rates).

### 4.2 Agência Brasil / EBC

Arquivo processado:

`data/processed/agencia_brasil_meio_ambiente.csv`

Campos utilizados:

- `titulo`;
- `data_publicacao`;
- `texto`;
- `url`;
- `origem`.

As notícias foram coletadas de páginas HTML selecionadas da Agência Brasil utilizando Requests e BeautifulSoup e organizadas em CSV. O conteúdo é utilizado na página de notícias e na recuperação lexical de contexto para algumas perguntas conversacionais.

Fonte: [Agência Brasil](https://agenciabrasil.ebc.com.br/).

A recuperação de notícias é lexical: procura correspondências de termos no conteúdo disponível. Não utiliza embeddings, banco vetorial ou busca semântica.

### 4.3 Outras entradas

- **CSV enviado pelo usuário:** pode complementar a exploração na área de dados, de acordo com as validações da aplicação. O envio não transforma o arquivo em fonte oficial.
- **Observações enviadas à API:** são armazenadas separadamente em `data/processed/observacoes.jsonl` e não são consideradas automaticamente dados oficiais.
- **Histórico conversacional:** mensagens de cada conversa são persistidas em arquivos JSON no diretório `data/conversas/`.

## 5. Arquitetura técnica

A solução utiliza:

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Interface | Streamlit | Dashboard multipágina, filtros, visualizações e chat |
| API | FastAPI | Endpoints de consulta, observações e conversas |
| Dados | CSV e Python | Leitura, normalização e cálculo de fatos quantitativos |
| Coleta de notícias | Requests e BeautifulSoup | Coleta de páginas HTML selecionadas |
| LLM | OpenRouter API | Geração de respostas conversacionais |
| Memória | JSON por UUID | Persistência do histórico de cada conversa |
| Testes | pytest | Testes automatizados da API e da memória |

### 5.1 Memória conversacional — TP5, Opção 1

O LLM remoto é acessado por meio da API OpenRouter. A aplicação não precisa baixar nem carregar os pesos de um modelo local.

A estratégia de memória combina:

1. histórico de mensagens do usuário e do assistente, persistido em arquivo JSON individual por identificador UUID;
2. notas simples extraídas por Python a partir das mensagens do usuário, incluindo nomes e siglas de Unidades Federativas reconhecidas pela implementação;
3. janela recente de até cinco mensagens enviada ao modelo;
4. fatos quantitativos calculados em Python a partir dos registros PRODES;
5. notícias recuperadas por correspondência lexical, quando houver correspondência.

O identificador da conversa é mantido na sessão do Streamlit e pode ser utilizado para retomar uma conversa. A API permite criar, consultar, atualizar por novas mensagens e excluir conversas.

Essa estratégia é uma memória conversacional baseada em histórico, notas e janela de contexto. Não é um sistema RAG semântico e não utiliza embeddings ou busca vetorial.

## 6. Requisitos

- Python compatível com as versões exigidas pelas dependências do projeto.
- Git, para clonar o repositório.
- Conexão com a internet para acessar a API OpenRouter durante o uso do assistente.
- Chave de API OpenRouter válida para utilizar a funcionalidade conversacional.

As dependências Python estão listadas em `requirements.txt`.

## 7. Instalação

Clone o repositório:

```bash
git clone https://github.com/tassiana-bastos/amazon-carbon-ods13.git
cd amazon-carbon-ods13
```

Recomenda-se criar e ativar um ambiente virtual.

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## 8. Configuração da API OpenRouter

A funcionalidade conversacional utiliza uma chave privada da OpenRouter. A chave é lida pelo backend FastAPI; não deve ser colocada no código-fonte nem exposta ao navegador.

1. Crie uma conta em [OpenRouter](https://openrouter.ai/).
2. Gere uma chave em [OpenRouter — API Keys](https://openrouter.ai/settings/keys).
3. Na raiz do projeto, copie o arquivo de exemplo:

**Windows PowerShell:**

```powershell
copy .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

4. Abra o arquivo `.env` e substitua o placeholder pela sua chave:

```dotenv
OPENROUTER_API_KEY=sua_chave_aqui
```

O arquivo `.env.example` contém também as variáveis opcionais de configuração:

```dotenv
OPENROUTER_MODEL=nvidia/nemotron-3.5-lightning:free
OPENROUTER_SITE_URL=
OPENROUTER_APP_NAME=Amazonia Legal ODS 13
API_BASE_URL=http://127.0.0.1:8000
```

`OPENROUTER_MODEL` define o identificador do modelo utilizado. O valor de exemplo pode ser substituído por outro identificador disponível na OpenRouter. A disponibilidade, os limites e as condições de uso dos modelos podem mudar.

**Segurança:** nunca publique, envie por e-mail ou inclua em capturas de tela o arquivo `.env` real ou sua chave. O `.env.example`, sem segredos, deve permanecer no repositório. Confirme que `.env` está listado no `.gitignore`.

## 9. Inicialização da aplicação

A aplicação depende de dois serviços em execução. Abra dois terminais na raiz do projeto e mantenha ambos ativos.

### Terminal 1 — API FastAPI

```bash
uvicorn api.main:app --reload
```

A API ficará disponível em:

- API: http://127.0.0.1:8000
- Swagger / documentação interativa: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

Para verificar se a API está saudável e se a configuração do LLM foi carregada, acesse:

http://127.0.0.1:8000/saude

A indicação de que a chave está configurada confirma que a variável foi carregada; não garante, por si só, que o provedor autenticou a chave com sucesso. A comunicação real é confirmada ao enviar uma pergunta pela página conversacional.

### Terminal 2 — Dashboard Streamlit

Com a API em execução, abra outro terminal na raiz do projeto e execute:

```bash
streamlit run app.py
```

O Streamlit exibirá no terminal o endereço local da aplicação. Normalmente:

http://localhost:8501

A página **Conversa com os dados** utiliza a URL da API definida por `API_BASE_URL`. Se a API estiver em outro endereço, ajuste essa variável no `.env` conforme a configuração da aplicação.

## 10. Testes

Com o ambiente virtual ativado e a partir da raiz do projeto, execute:

```bash
pytest -q
```

Para executar especificamente os testes de memória conversacional:

```bash
pytest -p no:cacheprovider -q tests/test_tp5.py
```

Os testes automatizados substituem a chamada externa ao OpenRouter por respostas controladas quando aplicável. Assim, verificam a lógica interna sem depender de créditos ou disponibilidade do provedor. Eles não substituem o teste real da integração.

### Teste manual da memória

1. Inicie a API e o Streamlit.
2. Abra **Conversa com os dados**.
3. Pergunte: `Qual UF apresentou o maior valor de desmatamento no ano mais recente disponível?`
4. Na mesma conversa, pergunte: `E qual foi o valor dessa mesma UF no ano anterior?`
5. Verifique se a resposta mantém a UF mencionada anteriormente e utiliza os fatos disponibilizados pela API.
6. Atualize a página e confira se a conversa pode ser retomada.
7. Utilize a opção de apagar conversa e confirme a exclusão.

Os valores apresentados devem ser conferidos com a base PRODES/TerraBrasilis. A resposta do LLM não substitui os cálculos realizados pelo código.

## 11. Limitações conhecidas

- A análise quantitativa depende dos campos e da cobertura do CSV PRODES/TerraBrasilis disponível no projeto.
- A ausência de registro para uma UF/ano não deve ser interpretada automaticamente como valor zero.
- Agregações de valores anuais devem ser interpretadas conforme a definição do indicador; a soma não representa necessariamente uma área geográfica única acumulada.
- A base de notícias é limitada às matérias coletadas e disponíveis no CSV processado.
- A recuperação de notícias é lexical e pode não encontrar matérias relevantes quando a pergunta utiliza termos diferentes dos presentes no texto.
- A memória de entidades reconhece nomes e siglas de UFs conforme as regras implementadas; não constitui memória semântica geral.
- O LLM pode gerar respostas incorretas. Valores numéricos devem ser derivados dos dados por Python e conferidos.
- A aplicação não implementa RAG semântico, embeddings ou busca vetorial.
- O projeto não realiza previsão de desmatamento nem mede diretamente emissões, estoque de carbono, carbono irrecuperável ou impactos sociais específicos.
- A integração depende da disponibilidade, autenticação e limites do serviço externo OpenRouter.
- Conversas e observações podem conter conteúdo fornecido por usuários e não devem ser tratadas como fontes oficiais verificadas.

## 12. Segurança e arquivos que não devem ser versionados

Não envie ao GitHub:

- `.env` (chave privada);
- `data/conversas/` (histórico das conversas);
- ambientes virtuais, como `.venv/`;
- diretórios de cache e `__pycache__/`;
- pesos de modelos locais ou arquivos temporários.

Antes de realizar um commit, confira:

```bash
git status
```

Confirme que `.env` e os arquivos de histórico conversacional não aparecem entre os arquivos preparados para envio.

---

## Referências

- [Repositório do projeto no GitHub](https://github.com/tassiana-bastos/amazon-carbon-ods13)
- [TerraBrasilis — INPE](https://terrabrasilis.dpi.inpe.br/app/dashboard/deforestation/biomes/legal_amazon/rates)
- [Agência Brasil](https://agenciabrasil.ebc.com.br/)
- [OpenRouter](https://openrouter.ai/)
- [OpenRouter — API Keys](https://openrouter.ai/settings/keys)
- [`docs/TP5_IMPLEMENTACAO.md`](docs/TP5_IMPLEMENTACAO.md)
- [`docs/API.md`](docs/API.md)
- [`docs/decisao_llm_api.md`](docs/decisao_llm_api.md)
- [`01_business_understanding/project_charter.md`](01_business_understanding/project_charter.md)
- [`02_data_acquisition_understanding/data_summary_report.md`](02_data_acquisition_understanding/data_summary_report.md)
