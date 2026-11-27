# AI-Powered Backend Application with LLM Integration

A FastAPI backend that parses the **CT-200 manual PDF** into a hierarchical tree, stores each ingestion as an **immutable version**, detects changes between versions, lets users make **version-pinned selections**, generates **LLM-based QA test cases**, and flags **stale** content when the source document changes. An offline fallback keeps the workflow usable without LLM credentials.

## Features

- **PDF hierarchy extraction** – converts the manual into a tree of sections and sub-sections.
- **Immutable versioning** – re-ingesting a document (v1 → v2) creates a new snapshot; earlier versions are never overwritten.
- **Change detection** – classifies nodes between versions as unchanged, changed, added or removed.
- **Browse and search APIs** – navigate the tree and search its content.
- **Version-pinned selections** – a selection stays tied to the version it was made on.
- **LLM-generated QA test cases** – produced from selected content, with an offline fallback when no LLM is configured or the call fails.
- **Staleness detection** – selections and generated test cases are marked stale when their source node changes or is removed in a newer version.
- **Automated tests** – pytest suite covering core behavior.

## Tech Stack

| Area | Technology |
|---|---|
| Language | Python 3.10+ |
| Framework | FastAPI, Uvicorn |
| Validation | Pydantic v2 |
| Persistence | SQLAlchemy 2.x + SQLite |
| PDF parsing | PyMuPDF, pypdf |
| Fuzzy matching | RapidFuzz |
| HTTP client (LLM calls) | httpx |
| Config | python-dotenv |
| Testing | pytest, pytest-cov |

## Project Structure

```
.
├── app/               # FastAPI application and backend logic
├── data/              # Input documents and local data
├── docs/              # Approach document and decision log
├── tests/             # Automated tests
├── .env.example       # Example environment configuration
├── .gitignore
├── pytest.ini
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/tungamdhanunjayasai/AI-Powered-Backend-Application-with-LLM-Integration.git
cd AI-Powered-Backend-Application-with-LLM-Integration
```

### 2. Create and activate a virtual environment

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
# macOS / Linux
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Fill in the variables listed in `.env.example`. If no LLM credentials are set, the application uses its offline fallback for QA generation. Never commit `.env` or API keys.

### 5. Run the server

```bash
python -m uvicorn app.main:app --reload
```

| URL | Purpose |
|---|---|
| http://127.0.0.1:8000/docs | Swagger UI |
| http://127.0.0.1:8000/redoc | ReDoc |

Exact endpoint paths and request bodies are documented in Swagger UI.

## Running Tests

```bash
python -m pytest -v
```

With coverage:

```bash
python -m pytest --cov=app
```

## Typical Workflow

1. Ingest the CT-200 PDF to create **v1** of the document tree.
2. Browse or search the tree.
3. Select nodes; each selection is pinned to v1.
4. Generate QA test cases for the selection (LLM, or offline fallback).
5. Ingest an updated PDF to create **v2**; v1 remains unchanged.
6. Compare v1 and v2 to see unchanged, changed, added and removed nodes.
7. Check which selections and test cases are now **stale**.

## Design Notes

- Versions are immutable so comparisons and pinned selections stay reliable.
- LLM output can be wrong; review generated test cases before relying on them.
- LLM calls can fail or be rate-limited, hence the offline fallback.
- SQLite suits local development and demos; use a managed database for multi-user production.

## Limitations and Next Steps

- Add integration tests for LLM failure and timeout paths.
- Improve API error handling and observability (structured logging).
- Add authentication and authorization.
- Support configurable LLM providers.

## Author

**Tungam Dhanunjaya Sai** – [GitHub](https://github.com/tungamdhanunjayasai-27138) · [LinkedIn](https://www.linkedin.com/in/tungamdhanunjayasai/)
