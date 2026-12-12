# HireMind-AI
Description - An enterprise-grade multi-agent AI recruitment platform for intelligent resume screening, skill matching, candidate evaluation, explainable ranking, and dynamic job requirement optimization using LangGraph
# Multi-Agent AI Recruitment and Resume Screening System

An AI-assisted system that reads resumes, matches them against a job description, scores and ranks
candidates with transparent rules, and produces reports for HR teams.

**The system supports decisions. A person makes every hiring decision.**

> **Status:** working prototype, not production-ready. See [Limitations](#limitations).

---

## Features

- Upload many PDF and DOCX resumes at once
- Extract education, employment, skills, certifications and projects
- Turn a job description into mandatory and desirable requirements
- Match candidates to requirements, with quotes from the resume as evidence
- Configurable scoring out of 100
- Ranking with explanations and tie detection
- Change requirements and see a before-and-after ranking
- Individual and consolidated reports (Word and Markdown)
- Administrator and reviewer roles, encryption, audit log and data deletion

## The six agents

| # | Agent | What it does | Uses AI |
|---|---|---|---|
| 1 | Resume Extraction | Turns a resume into a structured profile | Yes |
| 2 | Job Description Intelligence | Builds the requirement list | Yes |
| 3 | Skill Matching | Judges each requirement and each past role | Yes |
| 4 | Candidate Evaluation | Calculates the score and recommendation | No, fixed rules |
| 5 | Ranking | Orders candidates and explains changes | No, fixed rules |
| 6 | Recruitment Report | Writes candidate and HR reports | No, verified data only |

Agents 4 to 6 use no AI on purpose, so that scores are repeatable and reports cannot invent
qualifications.

## Workflow

```mermaid
flowchart LR
  S([HR: job and resumes]) --> J["2 Job Intelligence"]
  J --> E["1 Extraction"]
  E --> M["3 Matching"] --> V["4 Evaluation"]
  V --> R["5 Ranking"] --> P["6 Report"] --> H([HR review and decision])
```

Agents are coordinated with LangGraph and exchange validated Pydantic data.

## Technology

Python, LangGraph, Google Gemini API (Claude also supported), Pydantic, PyMuPDF, python-docx,
SQLAlchemy with SQLite, Streamlit, Pandas, Plotly, cryptography and Pytest.

---

## Installation

Requires Python 3.11 or later. Run all commands inside the `recruit` folder.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows Git Bash: source .venv/Scripts/activate
pip install -r requirements.txt

python scripts/setup.py --demo     # creates .env and users; save the passwords shown
python scripts/generate_data.py    # creates fictional sample resumes and job descriptions
python scripts/connect_ai.py gemini   # paste your Gemini API key when asked

streamlit run app/dashboard.py
```

Open http://localhost:8501 and sign in as `admin`.

**Next time:**

```bash
source .venv/bin/activate
streamlit run app/dashboard.py
```

## AI providers

| Command | Mode |
|---|---|
| `python scripts/connect_ai.py gemini` | Google Gemini |
| `python scripts/connect_ai.py claude` | Anthropic Claude |
| `python scripts/connect_ai.py offline` | Demo mode: simple rules, **not AI**, no key needed |

Restart the dashboard after switching. Screening makes about one API call per job description
and two per new resume.

### Privacy warning (Gemini)

On the **free** Gemini tier, Google may use submitted content to improve its products and human
reviewers may read it. **Do not upload real resumes** unless billing is enabled on your Gemini
project. See the [Gemini API terms](https://ai.google.dev/gemini-api/terms).

Never commit `.env` or share your API key.

---

## How to use

1. **Jobs:** create a job from `data/jobs/ml_engineer.txt` and check the requirements.
2. **Resumes:** upload files from `data/resumes/` and click **Run screening**.
3. **Ranking:** search, filter and compare candidates.
4. **Candidate profile:** see extracted details, evidence and add review notes.
5. **Analytics:** score distribution, skill coverage and experience.
6. **Jobs:** change requirements or weights, then **Save new version and rerank**.
7. **Reranking:** compare the old and new rankings with reasons.
8. **Reports:** download candidate or consolidated reports.

Sign in as `reviewer` for a blind view without names, contact details or original files.

## Scoring

| Criterion | Default weight |
|---|---|
| Technical skills | 35% |
| Relevant experience | 25% |
| Education | 15% |
| Projects | 15% |
| Certifications and additional skills | 10% |

- Only evidence found in the resume earns points.
- Mandatory requirements count twice as much as desirable ones within a criterion.
- Transferable skills earn 60% credit and partial matches 50%.
- Missing information is not treated as absence. A **ceiling** score shows what it could change.
- Experience is judged by relevance, and overlapping jobs are counted once.
- Mandatory status is **Meets**, **Verify** or **Gap**. Nobody is automatically rejected.
- By default, ranking orders by mandatory status first and then by score.

Weights can be changed by an administrator and must total 100.

## Evaluation scenarios

| Scenario | What it shows |
|---|---|
| Standard recruitment | 18 resumes processed, scored, ranked and reported |
| Missing information | Missing education, dates, skills or contacts are flagged |
| Irrelevant experience | Unrelated years do not add to relevant experience |
| Changing requirements | Reranking with history and reasons, without re-reading resumes |

Run all of them without the dashboard:

```bash
python scripts/run_demo.py     # uses the mode set in .env; results in demo_output/
```

In AI mode this makes many API calls and may reach free-tier limits.

## Security

- Role-based access control
- Hashed passwords with lockout after repeated failures
- Encrypted resume files and candidate data
- File type, size and content validation
- Tamper-evident audit log
- Configurable retention period with deletion of expired candidates
- API keys kept in environment variables
- No fields for protected characteristics

## Testing

```bash
python -m pytest
```

108 tests cover the agents, workflow, scoring, scenarios, security and dashboard. AI-provider
tests use simulated responses. The live Gemini connection check has also been run successfully,
but extraction and matching accuracy have not been measured.

## Project structure

```
app/dashboard.py          Streamlit dashboard
src/recruit/agents/       the six agents
src/recruit/workflow/     LangGraph workflow
src/recruit/scoring/      evidence checks and scoring
src/recruit/services/     access control and data handling
src/recruit/ingestion/    file reading and duplicate detection
src/recruit/llm/          Gemini, Claude and demo mode
src/recruit/db/           database, encryption and audit log
scripts/                  setup, AI connection, sample data, demo
tests/                    unit and integration tests
docs/                     design documents and JSON schemas
data/                     fictional resumes and job descriptions
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Rate limit (429) or failed candidates | Set `MAX_CONCURRENCY=1` in `.env`, restart and screen again |
| Model not found (404) | Set `GEMINI_MODEL` in `.env` to a model listed by the connect script |
| API key rejected | Delete the `GEMINI_API_KEY` line in `.env` and run the connect script again |
| `DATA_KEY is not set` | Run `python scripts/setup.py` |
| Forgot passwords | Delete `recruit.db` and `data/store/`, then run setup again (**erases all data**) |

Keep a backup of `DATA_KEY` from `.env`. Without it, stored data cannot be read.

## Limitations

- Accuracy and bias have not been tested.
- Redaction is partial; free text can still reveal personal characteristics.
- Scanned resumes are not supported (no OCR).
- Suitable for tens of resumes, not thousands.
- SQLite only; PostgreSQL has not been tested.
- No SSO, multi-factor login or ATS connector.
- No security review has been done.
- PyMuPDF is AGPL or commercially licensed.
- Get legal review before using real applicant data.

## Documentation

- [Architecture](docs/01_architecture.md)
- [Workflow](docs/02_workflow.md)
- [Database and schemas](docs/03_data_model.md)
- [Scoring](docs/04_scoring.md)
- [Resume extraction](docs/05_extraction.md)
- [Other agents](docs/06_agents.md)
- [Dashboard](docs/07_dashboard.md)
- [Security](docs/08_security.md)
- [Testing](docs/09_testing.md)

## Screenshots (demo mode)

![HR dashboard](docs/screenshots/overview.png)
![Candidate ranking](docs/screenshots/ranking.png)
![Reranking](docs/screenshots/reranking.png)
