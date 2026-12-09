# RobRun‑Score‑Analyzer

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0369a1?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-4f46e5?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-b45309?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

RobRun‑Score‑Analyzer is a full‑stack, cross‑platform tool designed to collect, process, and visualize in‑game scoring data for the popular racing series “RobRun.” Built with Python 3.11, Flask, PostgreSQL, and React, the project offers a robust API layer, a responsive web interface, and a lightweight command‑line client. Whether you are a data‑scientist analyzing performance trends, a developer integrating score‑analytics into a larger system, or a casual player looking to benchmark your races, this repository provides a clean, well‑documented foundation that can be customized to your needs.

---

## Overview

In competitive racing, understanding the nuances of how points are awarded, how they evolve over a season, and how they compare across different vehicles or tracks is essential. RobRun‑Score‑Analyzer addresses these needs by:

1. **Automated data ingestion** – Pulls race logs from the official API or local log files.
2. **Real‑time analytics** – Calculates per‑race, per‑driver, and per‑team statistics on the fly.
3. **Historical trend visualization** – Offers interactive charts that reveal performance over time.
4. **Extensible architecture** – Plug‑in support for new scoring rules or custom metrics.
5. **Security‑first design** – All user data is stored encrypted and accessed via authenticated endpoints.

The project is structured into three main layers:

- **Data Layer** – PostgreSQL database, SQLAlchemy ORM, and Alembic migrations.
- **API Layer** – Flask‑RESTful endpoints, JWT authentication, and rate limiting.
- **UI Layer** – React application using Material‑UI and Recharts for data presentation.

---

## Key Features

- **Bulk Log Import**
 Import thousands of race logs in a single batch operation, with progress tracking and error reporting.

- **Dynamic Scoring Engine**
 A rule‑based engine that can be reconfigured via JSON files, enabling instant adaptation to rule changes without redeploying.

- **Driver & Team Dashboards**
 Real‑time leaderboards, head‑to‑head comparisons, and season‑long performance summaries.

- **Export & API**
 CSV, JSON, and PDF exports; RESTful API for external integrations.

- **Role‑Based Access Control**
 Admin, analyst, and viewer roles with fine‑grained permissions.

- **Unit & Integration Tests**
 Coverage > 90% with pytest, ensuring reliability across releases.

- **Docker & Kubernetes Ready**
 Production‑ready Docker images and Helm charts for easy deployment.

---

## Configuration

The application relies on environment variables for all sensitive data and configurable settings. A `.env.example` file is provided to illustrate required variables.

```dotenv
# DATABASE
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=robrun
POSTGRES_USER=robrun_user
POSTGRES_PASSWORD=supersecret

# FLASK
FLASK_APP=app.py
FLASK_ENV=production
SECRET_KEY=another_super_secret_key

# JWT
JWT_SECRET=jwt_secret_key
JWT_ACCESS_TOKEN_EXPIRES=3600 # seconds

# LOGGING
LOG_LEVEL=INFO
LOG_FILE=/var/log/robrun/score_analyzer.log

# SCORING RULES
SCORING_RULES_PATH=./config/scoring_rules.json

# EMAIL (optional)
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=mail_user
SMTP_PASSWORD=mail_pass
```

### Scoring Rules

The scoring system is defined in `config/scoring_rules.json`. The file uses a declarative format that describes how points are awarded based on position, lap time, and bonus criteria. Example:

```json
{
 "base_points": [25, 18, 15, 12, 10, 8, 6, 4, 2, 1],
 "fastest_lap_bonus": 5,
 "pole_position_bonus": 3,
 "team_penalty_multiplier": 1.2
}
```

To introduce a new rule, add a new key and adjust the engine logic accordingly. The engine will automatically reload the configuration on startup.

---

## Usage Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourorg/RobRun-Score-Analyzer.git
cd RobRun-Score-Analyzer
```

### 2. Set Up the Environment

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy example environment file
cp .env.example .env
```

Edit the `.env` file with your own database credentials and secrets.

### 3. Database Migration

```bash
# Create database schema
alembic upgrade head
```

If you need to roll back:

```bash
alembic downgrade -1
```

### 4. Start the Backend

```bash
flask run
```

The API will be available at `http://localhost:5000`.

### 5. Seed Initial Data (Optional)

```bash
python scripts/seed.py
```

This script creates demo users, drivers, and teams.

### 6. Import Race Logs

```bash
python scripts/import_logs.py --source ./data/race_logs/
```

The script supports JSON, CSV, and plain text logs. It will populate the database and trigger analytics recomputation.

### 7. Start the Frontend

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:3000` to view the dashboard.

### 8. Production Deployment

A Docker Compose file is included for quick staging deployment:

```bash
docker compose up -d
```

For Kubernetes, use the provided Helm chart in `k8s/helm/robrun-score-analyzer`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Database connection refused** | Wrong credentials or PostgreSQL not running | Verify `POSTGRES_*` env vars and ensure the DB service is reachable. |
| **API returns 500 on `/scores`** | Scoring rule file missing or malformed JSON | Check `SCORING_RULES_PATH` and validate JSON syntax. |
| **Frontend fails to load charts** | `react-scripts` version mismatch | Delete `node_modules` and reinstall with `npm ci`. |
| **Unit tests fail randomly** | Race condition in async tasks | Increase `pytest-timeout` or add retry logic. |
| **Docker container logs show “out of memory”** | Insufficient RAM allocated | Raise Docker memory limits or optimize data caching. |

If the problem persists, inspect the log file specified in `LOG_FILE` and search for stack traces. The log level can be increased to `DEBUG` by setting `LOG_LEVEL=DEBUG` in `.env`.

---

## FAQ

**Q: Can I integrate this with my own racing simulator?**
A: Yes. The API exposes endpoints for adding custom race data. Simply POST to `/api/races` with the required JSON utility. The scoring engine will process the data automatically.

**Q: How do I add a new driver or team?**
A: Use the `/api/admin/driver` or `/api/admin/team` endpoints. Provide a JSON body containing the name and optional metadata. Example:

```json
{
 "name": "Speedster X",
 "country": "Germany"
}
```

**Q: Is there a way to schedule automatic imports?**
A: The `scripts/import_logs.py` script can be wrapped in a cron job or scheduled via Celery beat. The project includes a Celery worker that listens to a Redis queue for import tasks.

**Q: What is the licensing?**
A: The project is released under the MIT license. Feel free to use, modify, and distribute the code as long as the license terms are respected.

**Q: How do I contribute?**
A: Fork the repository, create a feature branch, run tests, and open a pull request. All contributions must follow the code style guidelines (PEP‑8 for Python, Airbnb for JavaScript) and include unit tests covering new functionality.

**Q: Can I export data to a BI tool?**
A: Yes. The API supports CSV and JSON exports. For more advanced integration, you can subscribe to the `score_updated` event via a WebSocket endpoint and push updates to your BI platform in real time.

**Q: Are there any security considerations?**
A: The application uses JWT authentication, HTTPS is recommended in production, and all passwords are hashed with Argon2. Rate limiting is enforced via Flask‑Limiter to mitigate abuse.

**Q: What if the scoring rules change mid‑season?**
A: Update the `scoring_rules.json` file and restart the backend. The engine will recompute all affected scores on the next data import, ensuring consistency.

**Q: Does the tool support multi‑language UI?**
A: The frontend is built with `react-i18next`. Add new translation files under `frontend/src/locales` and the UI will automatically pick them up.

**Q: How can I monitor the health of the application?**
A: Expose Prometheus metrics via the `/metrics` endpoint and use Grafana dashboards. The Docker Compose file includes a Prometheus and Grafana service for quick setup.

---

### Final Note

RobRun‑Score‑Analyzer is intended to be a modular, maintainable system that grows with your community. By adhering to clean architecture principles, comprehensive testing, and open‑source licensing, it invites developers worldwide to contribute and tailor the tool to their unique racing ecosystems. Happy racing, and may your data drive you to victory!