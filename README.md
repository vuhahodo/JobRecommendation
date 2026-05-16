# NCKH Job Matching System

## Quick Start
Install dependencies:
```bash
pip install -r requirements.txt
```
Ensure `db_job_tuan.xlsx` is in the project root.

Run the app:
```bash
python main.py
```
or
```bash
python web/app.py
```
Open browser:
`http://127.0.0.1:5000`

## Features
- CV upload & skill extraction
- Job matching with knowledge graph
- AI Interview practice
- Salary estimation
- Job search & dashboard

## Troubleshooting
- `SyntaxError in web/app.py`: Delete lines around 467-470 with backslashes, ensure proper indentation
- `db_job_tuan.xlsx not found`: Place Excel file in project root
- `Module not found`: Run `pip install -r requirements.txt`
- Server ready at `http://127.0.0.1:5000`
