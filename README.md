# AI Usage downloads

This is where the AI Usage apps look for updates. The phone reads `latest.json`, and the Windows and Mac app reads `latest-desktop.json`. The app files themselves are in `releases/`.

There is no source code here. The desktop update is accepted only when its signature matches the key built into the app, and Android only installs an update signed with the same key as the installed app.
