# API de Gerenciamento de Produtos — FastAPI, Pytest & PostgreSQL

![CI](https://github.com/yagojardimm/produtos-api-pytest-docker/actions/workflows/ci.yml/badge.svg)

API REST desenvolvida em **FastAPI** e **SQLAlchemy 2.0** para gerenciamento de produtos de e-commerce, com persistência em **PostgreSQL** via **Docker Compose** e suíte de **15 testes de integração automatizados (94% de cobertura)** executados contra um banco PostgreSQL isolado.

---

## Arquitetura de Ambientes

```mermaid
flowchart LR
    API["FastAPI + SQLAlchemy 2.0"] -->|"Dev (:5432)"| DBDev[("PostgreSQL Dev\nprodutos_db")]
    Pytest["Pytest + TestClient\n(dependency_overrides)"] -->|"Testes (:5433)"| DBTest[("PostgreSQL Test\nprodutos_test_db")]
```

---

## Tecnologias Utilizadas
- **FastAPI** & **Pydantic v2**
- **SQLAlchemy 2.0** & **PostgreSQL 15**
- **Pytest**, **pytest-cov** & **HTTPX** (`TestClient`)
- **Docker** & **Docker Compose**
- **GitHub Actions (CI)**

---

## Estrutura do Projeto

```text
produtos-api-pytest-docker/
├── main.py                      # API FastAPI (modelos SQLAlchemy, schemas e rotas)
├── conftest.py                  # Fixtures Pytest e isolamento do banco de testes
├── tests/
│   └── test_produtos.py         # Suíte com 15 casos de teste de integração e parametrização
├── .github/workflows/ci.yml     # Pipeline CI com PostgreSQL 15
├── docker-compose.yml           # Containers isolados de desenvolvimento e testes
├── Dockerfile
├── pytest.ini
└── requirements.txt
```

---

## Como Executar (Desenvolvimento)

```bash
git clone https://github.com/yagojardimm/produtos-api-pytest-docker.git
cd produtos-api-pytest-docker
docker compose up --build
```

- **Swagger UI:** `http://localhost:8000/docs`

---

## Como Executar os Testes Automatizados

Os testes rodam contra um container PostgreSQL dedicado na porta `5433` (`db_test`), sem afetar os dados de desenvolvimento:

### 1. Subir o banco de testes
```bash
docker compose up -d db_test
```

### 2. Executar Pytest com relatório de cobertura
```bash
pip install -r requirements.txt
pytest --cov=main --cov-report=term-missing -v
```

---

## Estratégia de Isolamento entre Testes

O isolamento de cada execução é garantido pela fixture `client` em [conftest.py](./conftest.py):

1. **Setup:** executa `Base.metadata.create_all(bind=engine_test)` criando tabelas limpas em `produtos_test_db`.
2. **Override de Dependência:** substitui `get_db` via `app.dependency_overrides` pela sessão de testes (`TestingSessionLocal`).
3. **Teardown:** limpa `dependency_overrides` e executa `Base.metadata.drop_all(bind=engine_test)`, garantindo banco 100% zerado para o próximo teste.

---

## Saída Esperada (15 testes · 94% de cobertura)

```text
collecting ... collected 15 items

tests/test_produtos.py::test_listar_produtos_banco_vazio PASSED                         [  6%]
tests/test_produtos.py::test_criar_produto_e_verificar_persistencia PASSED              [ 13%]
tests/test_produtos.py::test_criar_produto_aparece_na_listagem PASSED                   [ 20%]
tests/test_produtos.py::test_buscar_produto_por_id_sucesso PASSED                       [ 26%]
tests/test_produtos.py::test_buscar_produto_id_inexistente PASSED                       [ 33%]
tests/test_produtos.py::test_deletar_produto_sucesso PASSED                             [ 40%]
tests/test_produtos.py::test_deletar_produto_e_confirmar_remocao PASSED                 [ 46%]
tests/test_produtos.py::test_deletar_produto_inexistente PASSED                         [ 53%]
tests/test_produtos.py::test_criar_produto_payload_invalido[...6 cenários...] PASSED    [ 93%]
tests/test_produtos.py::test_isolamento_banco_entre_testes PASSED                       [100%]

Name      Stmts   Miss  Cover   Missing
---------------------------------------
main.py      66      4    94%   90-93
---------------------------------------
TOTAL        66      4    94%

======================== 15 passed ========================
```
