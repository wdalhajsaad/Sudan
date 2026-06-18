# 🇸🇩 Sudan Demographic Intelligence Platform

A professional, real-time demographic intelligence web platform for Sudan — built with Flask, inline SVG maps, live population simulation, and interactive data visualizations.

## ✨ Features

- **Interactive SVG Map** — All 18 Sudan states with hover tooltips, click-to-expand detail panel, zoom/pan, and density-based coloring
- **Real-Time Population Engine** — Live birth/death simulation updated every 3 seconds using UN/World Bank vital statistics
- **Bilingual UI** — Full Arabic (RTL) and English (LTR) support with instant toggle
- **Dark / Light Mode** — Persisted per browser session
- **Live Dashboard** — Births today, deaths today, net increase, gender distribution, density
- **Growth Chart** — Historical population 2015–2024 with Chart.js
- **Live Ticker** — Per-second and per-hour birth/death rates
- **State Rankings** — Top 5 by population, education, birth rate, density
- **State Search** — Instant autocomplete in both languages
- **State Detail Panel** — Slides up with 8 key metrics per state
- **Responsive** — Desktop fullscreen + mobile stacked layout

## 🗂️ Project Structure

```
sudan_dashboard/
├── app.py                  # Flask entry point
├── requirements.txt
├── README.md
├── api/
│   ├── __init__.py
│   └── routes.py           # REST API blueprints
├── utils/
│   ├── __init__.py
│   └── data.py             # Population engine + state data
├── templates/
│   └── index.html          # Main page with inline SVG map
└── static/
    ├── css/
    │   └── style.css       # Full design system
    └── js/
        └── main.js         # Frontend engine
```

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the development server
python app.py

# 3. Open in browser
open http://localhost:5000
```

## 🔌 REST API Endpoints

| Endpoint | Description |
|---|---|
| `GET /api/state-data` | All 18 states with live population |
| `GET /api/state-data/<key>` | Single state data |
| `GET /api/live-stats` | Real-time national statistics |
| `GET /api/map-data` | Map-optimized lightweight payload |
| `GET /api/growth-history` | Historical population 2015–2024 |
| `GET /api/rankings` | State rankings by 4 metrics |

## 📊 Data Sources

Data derived from:
- **UN DESA** — Population estimates and vital rates
- **World Bank** — Development indicators
- **WHO** — Health statistics (smoking, infant mortality)
- **Sudan CBS** — Central Bureau of Statistics (state-level breakdown)
- **OCHA HDX** — Humanitarian Data Exchange

## 🛠️ Production Deployment

```bash
# With gunicorn (install separately on supported platforms)
gunicorn -w 4 -b 0.0.0.0:8000 app:app

# Or with waitress (cross-platform)
pip install waitress
waitress-serve --port=8000 app:app
```

## 🗺️ Sudan States Covered

All 18 states: Northern, River Nile, Red Sea, Kassala, Gedaref, Khartoum, Omdurman, Gezira, White Nile, Sennar, Blue Nile, North Kordofan, South Kordofan, North Darfur, West Darfur, Central Darfur, South Darfur, East Darfur.

## 📝 License

MIT — Free for educational and research use.
"# Sudan" 
