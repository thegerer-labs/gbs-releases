<p align="center">
  <img src="https://myebstudios.github.io/gerer-build-studio-site/assets/studio-icon.png" width="84" height="84" alt="">
</p>

<h1 align="center">Gérer Build Studio</h1>

<p align="center">A desktop workspace for building your own team of AI Buddies.<br>
Give each Buddy a role and work together in rooms with shared tasks, files, and live previews.</p>

<p align="center">
  <a href="https://myebstudios.github.io/gerer-build-studio-site/">Official website</a> ·
  <a href="https://github.com/thegerer-labs/gbs-releases/releases">Releases and downloads</a>
</p>

## Download the alpha

The current prerelease is **v0.1.23 (Internal alpha · 2026-12-07)** for **Apple silicon Macs**. Open the release for the DMG installer, ARM64 ZIP archive, and `SHA256SUMS-0.1.23.txt`.

**[View the v0.1.23 release →](https://github.com/thegerer-labs/gbs-releases/releases/tag/v0.1.23)**

**Windows x64** testers stay on **[v0.1.21](https://github.com/thegerer-labs/gbs-releases/releases/tag/v0.1.21)**. v0.1.23 has no Windows installer.

> [!IMPORTANT]
> This `v0.1.23` Apple silicon installer is signed with an Apple Development certificate and is **not notarized**, so macOS Gatekeeper may block first launch on other Macs. Drag **Gérer Build Studio** into **Applications** (choose **Replace** if updating) and, if prompted, allow it via **System Settings → Privacy & Security → Open Anyway** (or right-click the app and choose **Open**).

## What’s new in v0.1.23

- **Preview tabs & new-tab home:** Persistent multi-tab Preview with a cleaner 2-row toolbar, browsable `#` project-tree address dropdown, draggable start-page pins (plus right-click pin/unpin), animated pixel-art Buddy vignettes on empty tabs, designed loading/error/empty states, and a redesigned Share modal with a live capture thumbnail and searchable Buddies & Rooms picker.
- **Preview comments & Buddy viewer control:** Leave inline text, box/area, pin, and timestamped audio/video comments across documents, PDFs, images, code, and HTML; multi-select **Send to Buddy** handoff with compact comment, file, and project pills; Buddies can read, add, and resolve comments and drive Preview viewers directly.
- **Local Read-Aloud (Kokoro TTS):** Click **Read aloud** on any Buddy reply for on-device Kokoro TTS in a dedicated Web Worker, with 10 US/UK voices under **Buddy Settings → Voice & Read Aloud**, a floating bottom-right mini-player, and a cancellable one-time ~80 MB voice model download banner.
- **UI/UX polish & reliability:** Shared Button/Dialog/EmptyState primitives, unified pill buttons, WCAG light-mode and warning contrast fixes, unified in-app update surface pointed to `thegerer-labs/gbs-releases`, image pinch-zoom, preserved chat scroll & unsent drafts across switches and dock/undock, persistent ElevenLabs sign-in, Room Goals enabled by default, and lower idle CPU.
- **Known notes:** Newly registered projects appear immediately in the Preview `#` address dropdown, and appear in the new-tab **Quick picks** section after restarting Studio. Local Read Aloud needs an internet connection for the one-time ~80 MB Kokoro voice model download.

See the [v0.1.23 release notes](https://github.com/thegerer-labs/gbs-releases/releases/tag/v0.1.23) for full details and SHA-256 checksums.

## Updating Studio

- **On 0.1.17 or earlier?** Install `v0.1.23` (Apple silicon Mac) manually once to switch to the public update feed.
- **On 0.1.18 or 0.1.19?** Open **Settings → About & Updates → Check now**. Update checks work without a GitHub login; Studio detects the new version and opens the DMG link in your browser for manual installation.
- **On 0.1.20 or later?** Studio downloads new installers for your platform directly inside the app. On a Mac, open the downloaded installer and replace Studio in Applications to finish updating.

## Feedback

Send alpha feedback and bug reports to the Studio team. Include your Studio version, macOS version, and the steps that led to the problem.

This repository hosts published installers and the public update feed. The source code is private.
