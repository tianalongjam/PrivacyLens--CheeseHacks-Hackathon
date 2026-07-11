# PrivacyLens

PrivacyLens scans the apps on your phone and tells you, in plain English, what they're actually doing with your data. Give it an app name (or a screenshot of your home screen) and it returns a 0–100 privacy score, a breakdown of risky permissions, real ad/analytics trackers, and an AI-generated "guilt trip" explaining what that means for you.

Built at CheeseHacks 2026.

## Features

- **Privacy Score (0–100)** — weighted scoring based on permissions (microphone, precise location, camera, contacts, SMS, etc.) and the number of embedded trackers, with extra penalties for suspicious permission combos (e.g. camera + microphone + location).
- **Plain-English risk breakdown** — every permission is classified as `HIGH` / `MEDIUM` / `LOW` with a human-readable explanation of why it's scary.
- **AI guilt trip** — Gemini generates a short, personalized explanation of what an app's data collection means for a college student.
- **Phone screenshot scan** — upload a screenshot of your app drawer and Gemini Vision identifies every app in it, which then get scored automatically.
- **App comparison** — pit two apps against each other and see which one respects your privacy more.
- **Full phone audit** — score a whole list of apps at once and get an overall phone health score.
- **Privacy time machine** — see how an app's data collection has grown over the years (TikTok, Instagram, Signal built in).
- **Safer alternatives** — suggested privacy-friendlier swaps for common apps (e.g. WhatsApp → Signal).

## Architecture

```
CheeseHacks2026/
├── main.py              # FastAPI app — HTTP routes
├── scorer.py             # Privacy scoring engine (pure functions, no I/O)
├── app_database.py        # Hardcoded real-world data for common apps (demo-safe, no network calls)
├── data_fetcher.py        # Live data fetcher — Exodus Privacy API + Google Play scraper fallback
├── gemini_helper.py       # Gemini API integration (guilt-trip text + screenshot app detection)
├── cache/app_data.json    # Local cache for data_fetcher.py results
├── requirements.txt
└── privacylens-frontend/  # React (Create React App) frontend
```

**Request flow:** `main.py` receives a request → looks up app data via `app_database.get_app_data()` (falls back to `data_fetcher.py`'s live Exodus/Google Play lookup for apps not in the local database) → runs it through `scorer.analyze_from_fetcher()` to get the privacy score and permission breakdown → optionally calls `gemini_helper.generate_guilt_trip()` to add an AI-generated explanation.

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn
- **AI:** Google Gemini (`gemini-2.5-flash`) for guilt-trip text generation and screenshot vision
- **Data sources:** [Exodus Privacy](https://reports.exodus-privacy.eu.org) API, Google Play Store (via `google-play-scraper`), plus a hardcoded local database for demo reliability
- **Frontend:** React (Create React App)

## Setup

### Backend

```bash
# From the repo root
pip install -r requirements.txt
pip install fastapi uvicorn python-dotenv google-genai

# Add your Gemini API key
echo "GEMINI_API_KEY=your_key_here" > .env

# Run the API
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.

### Frontend

```bash
cd privacylens-frontend
npm install
npm start
```

The frontend runs at `http://localhost:3000`.

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | API key for Google Gemini, used for guilt-trip generation and screenshot app detection |

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check |
| `GET` | `/app/{name}` | Full privacy analysis for a single app, including AI guilt trip |
| `GET` | `/compare/{app1}/{app2}` | Compares two apps and returns the privacy winner |
| `POST` | `/audit` | Scores a list of apps and returns an overall phone health summary |
| `POST` | `/scan-phone` | Upload a screenshot; detects apps via Gemini Vision and scores each one |
| `GET` | `/timeline/{name}` | Shows how an app's permission footprint has grown over time |

## Testing

```bash
python test.py           # end-to-end smoke test (score + screenshot scan)
python test_fetcher.py    # tests the live data_fetcher against Exodus/Google Play
```