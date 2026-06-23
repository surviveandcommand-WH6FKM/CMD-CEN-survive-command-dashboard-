# 🌪️ SURVIVE & COMMAND: WH6FKM EM40WL CMD-CEN

> **Real-Time Situational Awareness Dashboard for Ham Radio Operators & Emergency Responders**

**Status:** 🟢 **LIVE / HURRICANE SEASON READY**

A mission-critical, single-file dashboard designed for **WH6FKM** (EM40WL) to monitor weather, propagation, and emergency traffic during storms. Built for live streaming, remote operations, and rapid situational awareness.

---

## 🚀 Features

- **🌪️ Hurricane & Storm Tracking:** Real-time NHC tracks, radar loops, and lightning maps.
- **📡 Ham Radio Intelligence:** Solar flux, K-Index, HF propagation, and PSK Reporter data.
- **🤖 AI Command Center:** A simulated AI assistant (ready for API integration) to query band conditions and weather.
- **📡 Live RSS Feeds:** Aggregated emergency feeds from NHC, ARRL, and AMSAT.
- **📱 Cross-Device:** Works on Desktop, iPad, and Mobile. Optimized for OBS Streaming.
- **🛡️ Offline Capable:** Core layout works without internet; data feeds require connection.

---

## 🖥️ How to Use

### Option A: Live Web (Recommended)
1.  Visit the hosted version: `https://[YOUR-USERNAME].github.io/[REPO-NAME]/`
2.  **iPad:** Tap Share → "Add to Home Screen" for app-like access.
3.  **OBS:** Add as a **Browser Source** (URL: [Your GitHub Pages Link], Width: 1920, Height: 1080).

### Option B: Local Host
1.  Download `index.html`.
2.  Open in any modern browser (Chrome, Edge, Safari).
3.  *Note: Some RSS feeds may require a local server or CORS proxy to load correctly.*

---

## 🛠️ Customization

Edit the `CONFIG` object in `index.html` to tailor the dashboard:

```javascript
const CONFIG = {
  callsign: "WH6FKM",
  images: [
    // Add your specific storm tracking URLs here
    ["NHC HURRICANE TRACK", "https://www.nhc.noaa.gov/forecast_maps/forecast_track.gif"],
    // ...
  ],
  feeds: [
    // Add your preferred emergency RSS feeds
    { url: 'https://www.nhc.noaa.gov/rss/forecast.xml', title: 'NHC HURRICANE' }
  ]
};
