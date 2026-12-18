# c2-relay

Beacon relay + device panel for Lab-STAR payloads. Receives the payload's
existing JSON beacon (same body it already POSTs to Apps Script) and renders
a live device list.

## Deploy (Render)
- New Web Service -> connect GitHub repo `c2-relay`
- Build: `npm install`
- Start: `node server.js`
- Free tier is fine

## Endpoints
- `POST /api/beacon` — JSON beacon intake
- `GET  /api/devices` — device list
- `GET  /` — panel

## Beacon body (as sent by the payload)
```json
{"ip":"1.2.3.4","device":"Infinix X6525D (API 34)","network":"WiFi","battery":"87%","link":"","port":8080,"stealth":false}
```
