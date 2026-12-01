# TrendPulse Studio (Android)

The APK is a thin native shell (Capacitor) that opens https://jarvis-vicecity.vercel.app/studio.
Screen changes are deployed to Vercel, so they need no reinstall. Rebuild the APK only when this
folder changes.

Native HTTP (CapacitorHttp) is the reason the app exists. It lets the phone send the video straight to:
- WoopSocial's storage, for Instagram and TikTok. The copy there is deleted after both posts go live.
- YouTube, through a resumable upload URL that the server creates.

So there is no middle storage.

## Build in the cloud (GitHub Actions)
1. Create a GitHub repo, for example `trendpulse-studio`, and push this folder to its `main` branch.
2. The **Build APK** workflow runs and attaches `TrendPulse-Studio.apk` to the release called "latest".
3. On the phone, open the repo → Releases → TrendPulse-Studio.apk → Install. Allow "Install unknown apps"
   for your browser when Android asks.

## Server side (Vercel env)
| Variable | Value |
|---|---|
| `WOOPSOCIAL_API_KEY_TREND` | The TrendPulse WoopSocial key. |
| `YOUTUBE_TRENDS_TOKEN` | Contents of `clipping/.tokens/youtube_trends.json`, after `trends.py auth`. |
| `STUDIO_OWNER_EMAIL` | Your Jarvis login. Nobody else can use the studio. |
