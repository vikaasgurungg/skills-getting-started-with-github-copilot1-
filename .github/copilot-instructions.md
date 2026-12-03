# Project instructions

## Project overview

- This is a small FastAPI application for a high-school extracurricular activities site.
- The backend and frontend are intentionally simple: no database, ORM, or frontend build system.
- Activity data is stored in the `activities` dictionary in `src/app.py`; process restarts reset all changes.

## Repository layout

- `src/app.py`: FastAPI application, API routes, and in-memory activity data.
- `src/static/index.html`: page structure and form markup.
- `src/static/app.js`: browser API calls and DOM behavior.
- `src/static/styles.css`: all application styling.
- `src/README.md`: brief application documentation.
- `requirements.txt`: Python dependencies.
- `.vscode/launch.json`: VS Code launch configuration.
- `.devcontainer/devcontainer.json`: development container setup.

## Run and validation

- Install dependencies from the repository root with `pip install -r requirements.txt`.
- Run the app with `python -m uvicorn src.app:app --reload --reload-include 'src/static/*'`.
- The VS Code **Launch Mergington WebApp** configuration runs the same application.
- Open `http://localhost:8000/` for the UI and `http://localhost:8000/docs` for Swagger UI.
- Add or update tests with pytest for behavior changes. Run focused tests with `python -m pytest <test-file>` and the full suite with `python -m pytest`.
- Before finishing, check that the application starts and relevant endpoints return valid responses.

## Backend conventions

- Keep the FastAPI app in `src/app.py` unless a change clearly requires splitting modules.
- Use the activity name as the route identifier and encode path values on the frontend.
- Return errors with `fastapi.HTTPException` and an appropriate status code and `detail` message.
- Preserve the existing JSON shape for activities:
  `description`, `schedule`, `max_participants`, and `participants`.
- Treat `participants` as an in-memory list and keep signup behavior synchronized with the UI.
- Validate activity existence and participant capacity before adding a signup.
- Prevent duplicate signups when adding signup validation.
- Do not introduce a database or persistent storage without an explicit request.

## Frontend conventions

- Keep the UI in `src/static/`; it is mounted by FastAPI at `/static`.
- Use browser `fetch` calls and vanilla JavaScript; do not add a framework or build tooling.
- Use `encodeURIComponent` for dynamic URL path and query values.
- Reuse the existing `success`, `error`, `hidden`, and `message` UI patterns.
- Display API `detail` messages for HTTP errors where available.
- Preserve responsive, accessible form labels and existing element IDs unless the UI change requires otherwise.
- Escape or construct dynamic HTML safely; do not introduce unsanitized user input into `innerHTML`.

## Change workflow

- Make the smallest complete change for the request and keep backend, frontend, and documentation in sync.
- Update `src/README.md` when endpoints or setup instructions change.
- Add focused pytest coverage for new or corrected API behavior; keep tests independent of server restart state.
- Do not commit generated caches, local environment files, logs, or unrelated exercise changes.
