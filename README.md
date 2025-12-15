# Holiday Multiplayer Trivia (GitHub Pages)

A lightweight real-time multiplayer trivia game (20 non-Christmas holiday questions) that runs on GitHub Pages using **Firebase Realtime Database** for syncing.

## Quick Start
1. **Create Firebase project** → Build → Realtime Database → Create Database (test mode OK while testing).
2. **Register Web App** (no hosting needed) and copy the config.
3. In `index.html`, replace the `firebaseConfig` placeholders with your values.
4. (Dev only) Set permissive rules while testing:
   ```json
   {
     "rules": { "rooms": { ".read": true, ".write": true } }
   }
   ```
   **Important:** Lock down rules before sharing widely.
5. **GitHub Pages**: create a repo, upload `index.html`, `.nojekyll`, and `README.md`. Enable Settings → Pages → Source: `main` branch `/ (root)`.
6. Open the Pages URL, create a room code, set your display name, and play.

## How it works
- First player in a room becomes **host** (gets Start/Next buttons).
- First correct submitted answer **wins the round** (transaction locks it).
- 20 questions are embedded in `index.html` (client-visible).

## Notes
- Prevent cheating by moving answer validation to a server later (Cloud Functions/Supabase) and tightening security rules.
