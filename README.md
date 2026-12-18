# raisegoodkids
Product & Architecture Overview

Raise Good Kids is a full-stack mobile application designed to help families build financial literacy and accountability through daily responsibilities, savings goals, and paid household gigs.

https://www.linkedin.com/posts/valsavransky_at-back-to-school-night-this-year-my-daughter-activity-7519124307013238784-0kos

• Stack: React Native (Expo / TypeScript) frontend (src/, App.tsx) paired with a Node/Express backend (server/) and PostgreSQL database.
• AI-First Development Workflow: Built and iterated end-to-end using structured agentic workflows (.claude/, CLAUDE.md, AGENTS.md) alongside automated data-driven product analytics to track beta engagement and feature adoption.

## Running the app (no local Node install needed)

This repo is set up for [GitHub Codespaces](https://github.com/features/codespaces):

1. On GitHub, click **Code → Codespaces → Create codespace on `<branch>`**.
2. Wait for the codespace to build — it installs dependencies automatically.
3. In the codespace terminal, run:
   ```
   npx expo start --tunnel
   ```
4. Scan the QR code that appears with the **Expo Go** app on your phone ([iOS](https://apps.apple.com/app/expo-go/id982107779) / [Android](https://play.google.com/store/apps/details?id=host.exp.exponent)).

