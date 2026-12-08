# Privacy Policy — CarBox Remote

*Last updated: December 7, 2026*

**CarBox Remote** (`com.symbiolabs.carboxremote`) and **CarBox Remote Pro** (`com.symbiolabs.carboxremote.pro`), developed by **Symbio Labs**, are built with a strict **100% Offline & Zero-Tracking** architecture.

## 1. Data We Do NOT Collect
- We do **not** collect, store, sell, or transmit any personal information, GPS location, browsing history, audio files, or usage analytics.
- All remote control commands (touchpad cursor, keyboard input, split-screen, offline music playback, and startup routines) run **100% locally** over your Android AI Box's local Wi-Fi network (`http://carbox.local:8080`).

## 2. Permissions Explained
- **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`)**: Used solely to render and move the virtual mouse cursor and perform Tap, Drag, Back, Home, Recents, and Split-Screen actions on your car display. No screen text, passwords, or personal data are ever read or transmitted off-device.
- **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`)**: Optional; used solely to display the currently playing song title/artist on your phone remote UI.
- **Audio Storage (`READ_MEDIA_AUDIO`)**: Optional; used solely to list and play your local offline music files stored on the Android Box or SD card.
- **Foreground Service (`FOREGROUND_SERVICE_SPECIAL_USE`)**: Keeps the local Wi-Fi HTTP server (`port 8080`) alive while driving.

## 3. Contact
For support or questions, contact us at:
- Facebook Page: https://www.facebook.com/profile.php?id=61596766269149
- Telegram Support: https://t.me/CarBoxRemoteBot
- GitHub: https://github.com/symbiolabs-app/carbox-remote
