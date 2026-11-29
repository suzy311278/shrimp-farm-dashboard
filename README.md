# 🦐 AquaCore Systems — Shrimp Farm IoT Dashboard

**Hey Harsha bhaiya 🙏** — Welcome to the frontend repo for our shrimp farm IoT automation project.  
The AWS backend is **live and working end-to-end**. Your job is to continue building the UI and add the features listed in the checklist below.

---

## 🏗️ System Architecture

```
[Shrimp Farm Sensor Device]
         │
         │  MQTT over TLS (port 8883)
         ▼
   ┌─────────────────┐
   │  AWS IoT Core   │  ← Device: shrimp-farm-controller
   │  (ap-southeast-2)│    Topics: shrimp/farm/data
   └────────┬────────┘
            │  IoT Rule → triggers Lambda
            ▼
   ┌─────────────────┐
   │  AWS Lambda     │  ← Processes & validates sensor payload
   └────────┬────────┘
            │  PutItem
            ▼
   ┌─────────────────┐
   │  AWS DynamoDB   │  ← Stores all telemetry (ph, do, aeration, timestamp)
   └────────┬────────┘
            │  API Gateway integration
            ▼
   ┌─────────────────────┐
   │  AWS API Gateway    │  ← REST API (prod stage)
   │  (REST, prod stage) │
   └────────┬────────────┘
            │  HTTPS
            ▼
   ┌─────────────────┐
   │  index.html     │  ← You are here 👇
   │  (This Repo)    │
   └─────────────────┘
```

**Mock sensor device:** `shrimp-farm-controller` runs on a local script that publishes to AWS IoT Core every few seconds via MQTT TLS. The device automatically:
- Turns aeration **ON** when DO drops below **5.0 mg/L**
- Turns aeration **OFF** when DO rises above **7.5 mg/L**

---

## 🌐 Live API Endpoints

**Base URL:** `https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod`

### GET `/sensors` — Fetch Sensor Data

| Query Param | Type   | Description                                      |
|-------------|--------|--------------------------------------------------|
| `limit`     | number | Number of records to return (1 = latest, 50 = chart history) |
| `deviceId`  | string | Filter by device (use `shrimp-farm-controller`)  |

**Response format:**
```json
[
  {
    "ph": 8.29,
    "do": 6.53,
    "aeration": "ON",
    "deviceId": "shrimp-farm-controller",
    "timestamp": "1795065746738"
  }
]
```

**Examples:**

```bash
# Latest single reading
curl "https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod/sensors?limit=1&deviceId=shrimp-farm-controller"

# Last 50 readings for chart history
curl "https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod/sensors?limit=50&deviceId=shrimp-farm-controller"

# Latest reading (no device filter)
curl "https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod/sensors?limit=1"
```

---

### POST `/aeration` — Manual Aeration Control

Send a manual override command to the aeration system.

**Body:**
```json
{ "command": "ON" }
```
or
```json
{ "command": "OFF" }
```

**Examples:**

```bash
# Turn aeration ON
curl -X POST "https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod/aeration" \
  -H "Content-Type: application/json" \
  -d '{"command": "ON"}'

# Turn aeration OFF
curl -X POST "https://kexr53z1t9.execute-api.ap-southeast-2.amazonaws.com/prod/aeration" \
  -H "Content-Type: application/json" \
  -d '{"command": "OFF"}'
```

---

## 🚀 Running Locally

No build step needed — this is a plain HTML/CSS/JS single-file app.

```bash
# Option 1: Python (most systems have this)
python3 -m http.server 8080

# Option 2: Node.js
npx serve .

# Option 3: VS Code
# Install the "Live Server" extension and click "Go Live"
```

Then open: **http://localhost:8080**

---

## ⚠️ CORS Configuration (If Requests Fail in Browser)

If you open `index.html` directly from the filesystem (`file://`) or from a different domain, the browser will block requests to the API due to **CORS policy**.

**Fix:** Ask the backend owner to enable CORS on API Gateway:

In AWS Console → API Gateway → your API → each endpoint → Enable CORS:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, OPTIONS
```

Then redeploy the API to the `prod` stage.

**Workaround (built-in):** The dashboard includes a **Live Simulation Mode** — if 2 consecutive live fetches fail, it automatically switches to synthetic data generation that mimics real DO/pH behaviour, including the auto-control rules. Click "Toggle Live Simulation Mode" to switch manually.

---

## 📊 Sensor Data Specs

| Field      | Type   | Unit   | Range           | Notes                           |
|------------|--------|--------|-----------------|---------------------------------|
| `do`       | float  | mg/L   | 0 – 11          | Dissolved Oxygen                |
| `ph`       | float  | —      | 7.5 – 8.5 opt.  | pH level                        |
| `aeration` | string | —      | `"ON"` / `"OFF"` | Controlled by DO thresholds    |
| `deviceId` | string | —      | —               | `"shrimp-farm-controller"`      |
| `timestamp`| string | ms     | Unix ms (13-digit) | Convert: `new Date(Number(ts))` |

**Auto-control rules (running on backend/device):**
- DO **< 5.0 mg/L** → Aeration turns **ON** automatically
- DO **> 7.5 mg/L** → Aeration turns **OFF** automatically

---

## 📁 Project Structure

```
shrimp-farm-dashboard/
├── index.html          # Complete single-file SCADA dashboard
│                       #   - Chart.js DO & pH trend graphs (50 readings)
│                       #   - 5.0 & 7.5 mg/L threshold annotation lines
│                       #   - Live 10s polling to AWS API Gateway
│                       #   - Manual aeration ON/OFF buttons (POST /aeration)
│                       #   - CSV export (IST timestamps)
│                       #   - Sim fallback mode (auto-activates on CORS error)
│                       #   - Toast notifications
│                       #   - Responsive layout
├── README.md           # This file
└── .gitignore
```

---

## ✅ Handoff Checklist — Next Steps for Harsha bhaiya

Pick these up in order of priority:

- [ ] **CORS** — Get the AWS owner to enable `Access-Control-Allow-Origin: *` on both endpoints and redeploy the `prod` stage
- [ ] **Auth / Login page** — Add Cognito or simple API key auth so only authorised users can access the dashboard and send commands
- [ ] **Multi-pond dropdown** — Support selecting between multiple `deviceId` values (pond1, pond2, pond3...) from a dropdown; pass the selection as `?deviceId=` to the API
- [ ] **Additional sensors** — Add Ammonia (NH₃), Water Temperature, and Salinity sensor cards + chart series once those sensors are live
- [ ] **WhatsApp / Push alerts** — Integrate Twilio WhatsApp API or Firebase Cloud Messaging to send alerts when DO drops below threshold or aeration fails
- [ ] **Alert threshold configurator** — Allow users to set custom DO_LOW and DO_HIGH thresholds from the UI (store in localStorage or DynamoDB config table)
- [ ] **Historical date range picker** — Add date/time pickers so operators can query historical telemetry beyond the last 50 records
- [ ] **Pond health score** — Compute a composite score (DO + pH + aeration uptime) and display as a gauge/circular progress
- [ ] **Mobile PWA** — Add a `manifest.json` and service worker so the dashboard installs as a PWA on Android phones for field operators
- [ ] **WebSocket / MQTT over WebSocket** — Replace 10s polling with real-time push from AWS IoT Core using MQTT over WebSocket for sub-second updates
- [ ] **Dark/light mode toggle**
- [ ] **Internationalization (i18n)** — Add Hindi/regional language support for field operators

---

## 🛠️ Tech Stack (Current)

| Layer      | Technology                        |
|------------|-----------------------------------|
| Frontend   | Vanilla HTML + CSS + JavaScript   |
| Charts     | Chart.js v4.4 + chartjs-plugin-annotation |
| Fonts      | Google Fonts (Inter + JetBrains Mono) |
| Backend    | AWS IoT Core + Lambda + DynamoDB  |
| API        | AWS API Gateway (REST, prod)      |
| Region     | ap-southeast-2 (Sydney)           |
| Device     | shrimp-farm-controller (mock sensor script) |

---

## 📞 Contact

Raise a GitHub issue or reach out on WhatsApp if you need the backend credentials, AWS Console access, or have questions about the MQTT topic schema.

**All the best, Harsha bhaiya — the backend is solid. Go build something amazing! 🚀🦐**
