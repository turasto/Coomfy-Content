# Coomfy Content

Runtime data for the Coomfy Android app. Updating these files changes the app
content without shipping a new APK.

- `content.json` – pointer/config (catalog URL, events API).
- `catalog.json` – IPTV channels and radio stations (exported from the app).

The app caches both for a day and falls back to its bundled catalogue when
offline.
