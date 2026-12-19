# NagrikSetu

NagrikSetu is a citizen-first transparency prototype for discovering government services, viewing official fees and expected processing times, submitting grievances, and tracking applications through timestamped workflow stages.

> This is a college prototype. It is not an official Government of India portal and does not issue legally valid approvals.

## Run

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Prototype flow

- Overview shows active applications, recent updates, and citizen metrics.
- Find a service filters six cross-department services.
- Selecting a service displays its department, official fee, required documents, and expected timeline.
- My applications opens the application history.
- Selecting an application shows timestamped tracking stages.
- Grievance creates a mock routed grievance reference.

## Next implementation phase

Replace the mock arrays in `app.js` with Django REST Framework endpoints. The intended backend apps are `accounts`, `departments`, `services`, `applications`, `documents`, `payments`, `workflow`, `notifications`, `grievances`, `audit`, and `ai_services`, backed by PostgreSQL. AI results should remain advisory and separate from authorized government decisions.
