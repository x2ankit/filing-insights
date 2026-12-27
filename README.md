# FileSure: A Company's Story

![Python](docs/badges/python.svg)
![FastAPI](docs/badges/fastapi.svg)
![React](docs/badges/react.svg)
![TypeScript](docs/badges/typescript.svg)
![Methodology](docs/badges/methodology.svg)
![Tests](docs/badges/tests.svg)

Deterministic, evidence-backed corporate filing intelligence.  
Transforms raw company JSON filing records into a validated financial history, chronological corporate event ledger, Pareto-prioritised investigation report, and verifiable company story—without relying on an LLM for any calculation, normalization, or classification.

---

## Table of Contents

1. [Project Overview & Problem Statement](#1-project-overview--problem-statement)
2. [Key Capabilities & Supported Input Format](#2-key-capabilities--supported-input-format)
3. [Architecture & Data Processing Pipeline](#3-architecture--data-processing-pipeline)
4. [Three-Layer Data Separation](#4-three-layer-data-separation)
5. [Validation, Duplicate Detection & Revision Handling](#5-validation-duplicate-detection--revision-handling)
6. [Financial Metrics, Formulas & Unit Normalization](#6-financial-metrics-formulas--unit-normalization)
7. [Anomaly Detection & Reproducible Pareto Prioritisation](#7-anomaly-detection--reproducible-pareto-prioritisation)
8. [Corporate Timeline & Evidence Traceability](#8-corporate-timeline--evidence-traceability)
9. [Benchmark Results, Methodology & Limitations](#9-benchmark-results-methodology--limitations)
10. [Automated Testing Coverage & Verified Results](#10-automated-testing-coverage--verified-results)
11. [API Endpoints & Example Requests](#11-api-endpoints--example-requests)
12. [Installation & Local Development](#12-installation--local-development)
13. [Deployment Configuration](#13-deployment-configuration)
14. [Configuration & Environment Variables](#14-configuration--environment-variables)
15. [Error Handling & Input Limits](#15-error-handling--input-limits)
16. [Security, Privacy, Limitations & Future Improvements](#16-security-privacy-limitations--future-improvements)

---

## 1. Project Overview & Problem Statement

Financial due diligence on corporate filings is error-prone when raw filings are reviewed manually. This application addresses five core problems defined in [PRD_v1.1.md](specs/PRD_v1.1.md):

1. **Opaque raw records:** Filing JSON arrays mix financial statements, governance changes, share allotments, and loan filings in a flat list.
2. **Inconsistent units and periods:** Financial figures arrive in mixed units (`rupees`, `lakhs`, `crores`) and inconsistent date formats (`YYYY-MM-DD`, `DD/MM/YYYY`).
3. **Duplicates, revisions, and missing years:** Repeated filings, revised accounts, and absent financial years distort longitudinal performance if silently overwritten or treated as zero.
4. **Unexplained financial movements:** Large revenue or profit shifts require structured investigation rather than arbitrary percentage thresholds or premature error labels.
5. **Lack of evidence traceability:** Every material claim must remain traceable to its originating filing ID, raw reported values, and reproducible calculation.

---

## 2. Key Capabilities & Supported Input Format

### Capabilities
- **Field-level partial validation** preserving usable fields on partially invalid records without substituting missing values with zero.
- **Strict unit & calendar-date normalization** using Python `Decimal` arithmetic (`0` floating-point drift).
- **Duplicate & identifier-collision reconciliation** preserving immutable raw records while preventing double counting.
- **Explicit revision selection** retaining all historical versions while selecting the latest explicitly revised candidate.
- **Missing financial-year detection** distinguishing expected, represented, and missing periods.
- **Reproducible 4-dimension Pareto prioritisation** with no arbitrary weighted scores.
- **Responsive React + TypeScript BI dashboard** featuring light/dark themes, mobile-safe tables, and 50-record pagination in the 3-Layer Evidence Inspector.

### Supported Input Format
The backend accepts a UTF-8 JSON object containing a `filings` array (up to **10 MB** and **50,000 records**):

```json
{
  "note": "This company and every figure are made up.",
  "company": "Tarangini Packaging Private Limited",
  "filings": [
    {
      "id": "S1001",
      "form": "Incorporation",
      "filed": "2016-07-11",
      "financial_year": null,
      "directors": ["Meera Joshi", "Arvind Rao"],
      "capital_inr": 100000
    },
    {
      "id": "S1014",
      "form": "Accounts",
      "filed": "2017-10-28",
      "financial_year": "2016-17",
      "unit": "rupees",
      "revenue": 1840000,
      "profit": -310000
    }
  ]
}
```

| `form` Value | Key Validated Fields | Analytical Role |
|---|---|---|
| `Incorporation` | `filed`, `directors` (`list[str]`), `capital_inr` | Company identity & initial governance |
| `Accounts` | `filed`, `financial_year`, `unit`, `revenue`, `profit`, `note` | Financial history, margins, comparisons, revisions |
| `Annual return` | `filed`, `financial_year`, `shareholders` (`int >= 0`) | Shareholder count progression |
| `Share allotment` | `filed`, `shares` (`int >= 0`), `raised_inr` | Capital allotment & arithmetic quotient |
| `Director joined` / `Director left` | `filed`, `name` | Chronological governance events |
| `Loan registered` / `Loan repaid` | `filed`, `lender`, `amount_inr` | Loan filing chronology checks |
| *Any unknown form* | `id`, `filed` | Preserved with `UNKNOWN_FORM` note; no invented semantics |

---

## 3. Architecture & Data Processing Pipeline

The system is implemented as a **modular monolith** ([Architecture_v1.0.md](specs/Architecture_v1.0.md)):
- **Backend:** Python `3.12`, FastAPI, Pydantic v2, Python `Decimal`, standard-library data structures, synchronous in-memory execution.
- **Frontend:** React 19, TypeScript 5.7, Vite 6, `lucide-react` icons, custom CSS design tokens (light & dark themes).

```mermaid
flowchart LR
    subgraph INPUT["1. Input and validation"]
        direction TB
        A["Filing JSON"] --> B["FastAPI and parser<br/>Input limits · JSON checks · SHA-256"]
        B --> C["Layer 1<br/>RawRecord"]
        C --> D["Validation and normalization<br/>Dates · units · field-level issues"]
        D --> E["Layer 2<br/>NormalizedRecord"]
    end

    subgraph RECON["2. Reconciliation"]
        direction TB
        E --> F["Duplicate and revision handling<br/>Preserve source versions"]
        F --> G["Layer 3<br/>Selected financial records"]
    end

    subgraph ANALYZE["3. Deterministic analysis"]
        direction TB
        G --> H["Financial analysis<br/>FY coverage · margins · changes"]
        F --> I["Corporate events<br/>Company profile · timeline · loans"]
        H --> J["Findings and prioritisation"]
        I --> J
    end

    subgraph RESULT["4. Evidence and presentation"]
        direction TB
        J --> K["Evidence registry<br/>Claims linked to source filings"]
        K --> L["Deterministic company story"]
        L --> M["AnalysisReport"]
        M --> N["React dashboard"]
    end

    X["No LLM or AI model<br/>All processing and narrative generation are deterministic."]
    X -.-> L
```

---

## 4. Three-Layer Data Separation

Per **Architecture Decision Record v1.0**, the pipeline maintains three strictly separated data layers in [models.py](backend/app/models.py):

| Layer | Model | Mutability & Purpose |
|---|---|---|
| **Layer 1: Raw** | `RawRecord` (`frozen=True`) | Stores exact `position`, `filing_id`, `form`, and `raw_data` dict. Never mutated or overwritten. |
| **Layer 2: Normalized** | `NormalizedRecord` | Stores field-level `issues`, `exclusions`, `ProcessingOutcome`, parsed calendar `filed_date`, normalized `revenue_lakhs` / `profit_lakhs`, and `raw_ref` pointer to Layer 1. |
| **Layer 3: Selected Analytical** | `SelectedFinancialRecord` | Deduplicated, revision-reconciled `Accounts` per financial year, retaining `all_versions` and `selection_reason`. |

---

## 5. Validation, Duplicate Detection & Revision Handling

### Four Mandatory Processing Outcomes
Implemented in [validator_normalizer.py](backend/app/validator_normalizer.py):

| Outcome | Trigger Condition | Analytical Behaviour |
|---|---|---|
| `accepted` | All required fields for the form are valid (or unknown form with valid `id` and `filed`). | Included in all applicable analyses. |
| `partially_usable` | At least one field has a validation issue, but remaining fields support chronology, financials, or events. | Valid fields are used; affected analyses are explicitly listed in `exclusions`. |
| `excluded_from_specific_analysis` | Valid `filing_id`, but no applicable analysis has sufficient valid fields (e.g., `Accounts` with invalid date and unsupported unit). | Preserved in Layer 1 & 2 with field errors; excluded from calculations. |
| `untraceable` | Missing, empty, or non-string `id` (or non-object entry). | Preserved in Layer 1 & 2; excluded from source-attributed findings and timeline. |

### Date Validation (`DATE 001–006`)
Only two explicit calendar-date formats are accepted (no timezone assignment or rollover):
- `YYYY-MM-DD` (ISO)
- `DD/MM/YYYY` (declared day/month/year)

Impossible dates (e.g., `2021-02-29`) and unsupported formats (e.g., timestamps with `T`/`Z`) set `filed_date = None` and `usable_for_chronology = False` without invalidating valid financial values on the same record.

### Duplicate & Revision Rules (`DUP 001–004`, `VER 001–004`)
Implemented in [reconciler.py](backend/app/reconciler.py):
- **`DUP 001 / DUP 002` (Duplicate Representation):** Identical canonical content sharing a `filing_id` (e.g., `S1081` with `"29/10/2019"` and `"2019-10-29"`) is preserved in Layer 1 & 2 and counted **once** in Layer 3.
- **`DUP 003` (Identifier Collision):** Different content sharing a `filing_id` preserves **both** records and emits a `Confirmed data issue` finding.
- **`DUP 004` (Possible Duplicate):** Distinct `filing_id`s in the same FY with identical normalized revenue and profit emit an `Unresolved hypothesis` finding without merging.
- **`VER 001–004` (Revision Selection):** Multiple `Accounts` filings for the same FY are grouped; the latest filing with an explicit revision marker (`note` containing `"revised"` or `revised: true`) is selected (e.g., `S1171` over `S1166` for FY `2021-22`). Multiple versions without an explicit marker are flagged as `is_ambiguous_revision = True` (`VER 004`).

---

## 6. Financial Metrics, Formulas & Unit Normalization

All financial calculations use Python `Decimal` in [validator_normalizer.py](backend/app/validator_normalizer.py) and [financial_engine.py](backend/app/financial_engine.py).

### Unit Normalization (`UNIT 001–005`)
| Reported `unit` | Conversion to INR Lakhs | Example from `filings.json` |
|---|---|---|
| `"rupees"` | $\text{value} \div 100{,}000$ | `S1014`: `1,840,000` → `18.40` lakh |
| `"lakhs"` | $\text{value} \times 1$ | `S1239`: `8.91` → `8.91` lakh |
| `"crores"` | $\text{value} \times 100$ | `S1204`: `6.38` → `638.00` lakh |
| `null` / unknown | Rejected for normalization | Raw value preserved; excluded from financial normalization |

### Financial Year Coverage (`FY 001–004`)
- Expected years span consecutively from the earliest to latest represented `Accounts` FY.
- For `specs/filings.json`: **9 expected** (`2016-17` through `2024-25`), **8 represented**, **1 missing** (`2020-21`, treated as unavailable—never zero or interpolated).

### Margins & Percentage Change (`FIN 001–008`)
- **Profit Margin (%):** $\frac{\text{Profit}}{\text{Revenue}} \times 100$ when $\text{Revenue} > 0$. If $\text{Revenue} = 0$, margin is `undefined_zero_revenue`; if $\text{Revenue} < 0$, margin and conventional growth are suppressed (`suppressed_negative_revenue`).
- **Percentage Change (%):** $\frac{\text{Current} - \text{Previous}}{\text{Previous}} \times 100$ under the Methodology v1.1 sign-transition rules:

| Previous | Current | Behaviour |
|---|---|---|
| Positive | Positive | Calculate `%` change |
| Positive | Zero | `-100%` |
| Positive | Negative | Calculate `%` change and flag sign transition |
| Negative | Positive / Zero / Negative | Suppress `%` change; report absolute change and direction/transition |
| Zero | Non-zero / Zero | Undefined `%` change; report absolute change |
| Missing | Any | Comparison unavailable |

- **Non-Consecutive Gaps (`FIN 007`):** Adjacent represented years separated by missing years (e.g., `2019-20` → `2021-22` across `2020-21`) disclose `intervening_missing_years` and are never labeled ordinary YoY growth.

---

## 7. Anomaly Detection & Reproducible Pareto Prioritisation

Implemented in [events_findings_engine.py](backend/app/events_findings_engine.py):

- **No arbitrary fixed percentage thresholds (`ANM 004`):** Movements between adjacent represented FYs are surfaced when structural criteria hold (order-of-magnitude revenue shifts $\ge 2\times$ or $\le 0.5\times$, profit sign flips, or divergent revenue/profit directions).
- **Three Classifications:** `Confirmed data issue`, `Unusual financial pattern`, `Unresolved hypothesis`.
- **Four Independent Attributes:** `confidence`, `data_integrity_impact`, `financial_significance`, and `investigation_priority` are tracked separately.
- **Reproducible Pareto Dominance:** Candidates are compared across four dimensions (`movement_magnitude`, `cross_metric_consistency`, `data_quality_evidence`, `interpretive_impact`) using ordinal levels (`None`, `Low`, `Medium`, `High`, `Unknown`). Candidate $A$ dominates $B$ iff $A \ge B$ on all known dimensions and $A > B$ on at least one. `Unknown` is never treated as `Low`. Non-dominated candidates share the same `pareto_tier` without weighted tie-breaking.

---

## 8. Corporate Timeline & Evidence Traceability

- **Chronological Ledger (`CORP 001–005`):** Sorted by parsed `filed_date` ascending. Same-day filings (e.g., `S1130` & `S1131` on `2020-12-02`) receive a shared `same_day_group_id` (`SAMEDAY-2020-12-02`) without inventing intra-day order or causality.
- **Share Allotment (`S1077`):** Reports `4,500,000 / 15,000 = ₹300` as an arithmetic quotient per reported share, explicitly noted as not a verified issue price.
- **Loan Chronology (`LOAN 001–004`):** `S1190` (repayment filed `2019-06-30`) precedes `S1102` (registration filed `2020-01-20`) by `204` calendar days; classified as `Unresolved hypothesis` with `same_facility_verified = False`.
- **Evidence Registry & Claim Verification:** [story_engine.py](backend/app/story_engine.py) builds structured claims (`C001..Cnnn`) and an 8-section deterministic company story, verifying that every referenced `claim_id` exists in the registry.

---

## 9. Benchmark Results, Methodology & Limitations

### Targets vs. Measured Results
| Measure | PRD v1.1 Proposed Target | Measured Result | Status |
|---|---|---|---|
| Maximum JSON file size | `10 MB` (`10,485,760` B) | Enforced (`HTTP 200` at 10 MB; `HTTP 413` at 10 MB + 1 B) | Verified |
| Maximum filing records | `50,000` | Enforced (`HTTP 413` above `50,000`) | Verified |
| Processing time (`50,000` records) | `<= 10.000 s` | **`2.873 s`** (without `tracemalloc`) / **`16.494 s`** (with `tracemalloc`) | Measured |
| Peak traced memory (`50,000` records) | Not specified | `406.89 MB` (measured via `tracemalloc`) | Measured |

### Benchmark Methodology ([benchmark.py](backend/benchmark.py))
- **Environment:** Python `3.12.14` on Windows 11.
- **Synthetic Payload:** `50,000` valid `Accounts` records across 25 FYs (`7,145,042` bytes / `6.81 MB`).
- **Execution:** Run 1 timed `run_analysis_pipeline(raw_bytes)` with `time.perf_counter()` without `tracemalloc` (`2.873 s`); Run 2 enabled `tracemalloc.start()` to capture peak Python allocation (`406.89 MB`, `16.494 s` including instrumentation overhead).

---

## 10. Automated Testing Coverage & Verified Results

All automated checks were executed after the final code edits:

| Suite / Command | Result | Scope Covered |
|---|---|---|
| `pytest -v` (in `backend/`) | **17 passed in 1.86s** | [test_api_and_ingestion.py](backend/tests/test_api_and_ingestion.py) (10 tests: health, malformed/empty/invalid-root JSON, file upload, exact 10 MB & 50k limits), [test_original_dataset.py](backend/tests/test_original_dataset.py) (1 end-to-end test reconciling `specs/filings.json`), [test_synthetic_edge_cases.py](backend/tests/test_synthetic_edge_cases.py) (6 tests: impossible/unsupported dates, partial validation, untraceable & unknown forms, `DUP 003`/`DUP 004`, `VER 004`, zero/negative revenue & sign transitions). |
| `npm run build` (in `frontend/`) | **Passed in 3.47s** | TypeScript strict check (`tsc -b`) + Vite production bundle (`dist/index.html` `0.41 kB`, CSS `8.66 kB`, JS `266.06 kB`). |

---

## 11. API Endpoints & Example Requests

Defined in [main.py](backend/app/main.py):

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Service status, methodology version, and configured limits |
| `GET` | `/api/sample` | Runs deterministic pipeline on bundled `specs/filings.json` |
| `POST` | `/api/analyze` | Analyzes raw JSON payload in request body |
| `POST` | `/api/analyze-file` | Analyzes uploaded `.json` file (`multipart/form-data`, field `file`) |

**Example: Health Check**
```bash
curl http://127.0.0.1:8000/api/health
```
```json
{
  "status": "ok",
  "app": "FileSure: A Company's Story",
  "version": "1.0.0",
  "methodology_version": "v1.1",
  "max_file_size_bytes": 10485760,
  "max_records": 50000
}
```

**Example: Analyze Raw JSON**
```bash
curl -X POST http://127.0.0.1:8000/api/analyze \
  -H "Content-Type: application/json" \
  -d @specs/filings.json
```

---

## 12. Installation & Local Development

**Backend (conda `mldl` environment):**
```powershell
cd backend
conda run -n mldl pip install -r requirements.txt
conda run -n mldl python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

**Frontend (Node.js 24+ / npm 11+):**
```powershell
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173/`. Vite proxies `/api/*` requests to `http://127.0.0.1:8000` via [vite.config.ts](frontend/vite.config.ts).

---

## 13. Deployment Configuration

- **Frontend (Vercel):** [frontend/vercel.json](frontend/vercel.json) configures SPA rewrites (`/(.*) -> /index.html`). Set `VITE_API_BASE_URL` to the deployed backend origin.
- **Backend (Render / Docker):** [render.yaml](render.yaml) and [backend/Dockerfile](backend/Dockerfile) configure a Python 3.12 service. Set `CORS_ORIGINS` to the deployed frontend origin.
- **Public Deployment Status:** Planned; not yet publicly deployed (awaiting explicit approval).

---

## 14. Configuration & Environment Variables

### Backend ([config.py](backend/app/config.py))
| Variable | Default | Description |
|---|---|---|
| `APP_NAME` | `FileSure: A Company's Story` | Application title |
| `APP_VERSION` | `1.0.0` | API version |
| `METHODOLOGY_VERSION` | `v1.1` | Frozen analytical methodology version |
| `MAX_FILE_SIZE_BYTES` | `10485760` (10 MB) | Maximum upload/body size in bytes |
| `MAX_RECORDS` | `50000` | Maximum records in `filings` array |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated allowed CORS origins |
| `SAMPLE_DATASET_PATH` | `<repo>/specs/filings.json` | Path to bundled sample dataset |

### Frontend ([api.ts](frontend/src/api.ts))
| Variable | Default | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `""` (uses Vite `/api` proxy) | Backend API base URL for production builds |

---

## 15. Error Handling & Input Limits

All ingestion errors return a structured JSON payload `{"error": {"code": ..., "message": ..., "details": [...]}}` from [parser.py](backend/app/parser.py) and [main.py](backend/app/main.py):

| Error Code | HTTP Status | Condition |
|---|---|---|
| `EMPTY_INPUT` | `400` | Empty request body (`0` bytes) |
| `INVALID_ENCODING` | `400` | Non-UTF-8 payload |
| `INVALID_JSON` | `400` | Malformed JSON syntax (reports line & column) |
| `INVALID_ROOT_STRUCTURE` | `400` | JSON root is not an object |
| `MISSING_FILINGS_ARRAY` | `400` | Root object lacks `filings` key |
| `INVALID_FILINGS_TYPE` | `400` | Root `filings` value is not an array |
| `FILE_TOO_LARGE` | `413` | Payload exceeds `10,485,760` bytes (`10 MB`) |
| `RECORD_LIMIT_EXCEEDED` | `413` | `filings` array exceeds `50,000` records |
| `SAMPLE_NOT_FOUND` | `404` | Bundled `specs/filings.json` missing |

---

## 16. Security, Privacy, Limitations & Future Improvements

### Security & Privacy
- Uploaded filing payloads are processed synchronously in memory and **never logged** or persisted to disk.
- Each run computes a SHA-256 `dataset_hash` for reproducibility without exposing raw records in logs.
- CORS is explicitly restricted via `CORS_ORIGINS` (`allow_credentials=False`).

### Known Limitations
- **Chronology vs. Transaction Dates:** Filing dates do not prove underlying transaction dates, and same-day events do not establish causality.
- **Missing Years & External Registry:** Missing FYs (e.g., `2020-21`) and formal legal supersession (`S1171` vs. `S1166`) cannot be verified without external regulatory records.
- **Loan Facility Linkage:** Without explicit facility IDs, matching `Loan repaid` and `Loan registered` filings by lender and amount remains an `Unresolved hypothesis`.
- **In-Memory Only:** No database persistence, user accounts, or multi-company comparison in v1.0.

### Future Improvements (Deferred by ADR v1.0)
- Optional constrained LLM narrative layer validated strictly against the deterministic `evidence_registry`.
- Exportable PDF/CSV audit bundles, multi-company comparison, and calibrated statistical anomaly detection once multi-company historical baselines are available.
