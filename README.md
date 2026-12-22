# ForexFactory Calendar

![Node](https://img.shields.io/badge/Node-18%2B-3c873a?logo=node.js&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)
![Build](https://img.shields.io/badge/build-none-blue)
![License](https://img.shields.io/badge/license-MIT-blue)

**A tiny, zero-dependency unofficial API and web UI for the ForexFactory economic calendar.**

One file, no build step, no `npm install`. Returns events as JSON or CSV.

## Quick start

```sh
npm start          # or: node server.js
```

Open [http://localhost:3000](http://localhost:3000). Set `PORT` to change the port.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /api/v1/today` | Today's events |
| `GET /api/v1/yesterday` | Yesterday's events |
| `GET /api/v1/tomorrow` | Tomorrow's events |
| `GET /api/v1/high-impact` | Today's high-impact (red folder) events |
| `GET /api/v1/calendar` | Any date, filterable |
| `GET /api/v1/calendar/2024-05-15` | Events for one date |
| `GET /api/v1/calendar/2024-05-15.csv` | One date as CSV |
| `GET /api/v1/currencies` | Currencies in today's data |
| `GET /api/v1/metrics` | Cache and uptime stats |
| `GET /api/v1/spec` | Partial OpenAPI spec |
| `GET /api/health` | Health check |

The `/api/...` aliases work without `/v1` too.

## Filters

Combine any of these on `/api/v1/calendar`:

| Parameter | Description | Example |
| --- | --- | --- |
| `date` | `today`, `yesterday`, `tomorrow`, or `YYYY-MM-DD` | `?date=2024-05-15` |
| `currency` | Comma-separated codes | `?currency=USD,EUR` |
| `impact` | `High`, `Medium`, `Low`, `Non-Economic` | `?impact=High` |
| `search` | Word in the event title | `?search=CPI` |
| `hasActual` | Only events with a released number | `?hasActual=true` |
| `limit` | Max events returned | `?limit=10` |
| `format` | `json` (default) or `csv` | `?format=csv` |

## Response

```json
{
  "dateQueried": "2024-05-15",
  "totalEventsFound": 9,
  "returnedEventsCount": 1,
  "events": [
    {
      "id": "136928",
      "time": "8:30am",
      "currency": "USD",
      "impact": "High",
      "impactTitle": "High Impact Expected",
      "impactScore": 3,
      "title": "CPI m/m",
      "actual": "0.3%",
      "forecast": "0.4%",
      "previous": "0.4%",
      "actualStatus": "better"
    }
  ],
  "scraperEngine": "Jina HTML Reader",
  "notes": "Scraped via Jina HTML Reader.",
  "latencyMs": 0,
  "cached": true
}
```

`actualStatus` is `better`, `worse`, or `neutral`. `totalEventsFound` is the filtered count before `limit` is applied.

## CSV

```csv
Date,Time,Currency,Impact,ImpactScore,ImpactTitle,Title,Actual,Forecast,Previous,ActualStatus,Revised
"Wed May 15","8:30am","USD","High","3","High Impact Expected","CPI m/m","0.3%","0.4%","0.4%","better","false"
```

Works with spreadsheets: `=IMPORTDATA("https://your-domain.com/api/v1/calendar/today.csv")`

## Examples

```sh
curl "https://your-domain.com/api/v1/calendar?date=today&currency=USD&impact=High"
curl "https://your-domain.com/api/v1/calendar/2024-05-15.csv" -o calendar.csv
```

```js
const res = await fetch("https://your-domain.com/api/v1/calendar?date=today&impact=High");
const { events } = await res.json();
for (const e of events) console.log(e.time, e.currency, e.title, e.actual);
```

```py
import requests

res = requests.get("https://your-domain.com/api/v1/calendar",
                   params={"date": "today", "currency": "USD,EUR", "impact": "High"})
for e in res.json()["events"]:
    print(e["time"], e["currency"], e["title"])
```

## How it works

- Scrapes via `r.jina.ai`, then direct ForexFactory HTML, then the FairEconomy weekly JSON feed (direct, with a Jina reader fallback).
- Caches successful results in memory (max 100 dates): 3 min for current/future dates, 24 h for past dates.
- Returns `503` if every source fails, so outages are never disguised as empty days.
- Open CORS, JSON errors, `HEAD`/`OPTIONS` support, and a safe HTML parser with no external libraries.
- Times are as published by ForexFactory; no timezone conversion.

## Layout

```
server.js           scraping, cache, API routes, static serving (no dependencies)
public/index.html   web UI (inline CSS + JS)
```

## Notes

Unofficial and unaffiliated with ForexFactory. Scraping their calendar may conflict with their terms of use — take care, love you.

Released under the [MIT License](LICENSE) — use it, copy it, modify it, sell it, full control.
