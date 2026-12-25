# Bloxly Web Preview

This public repository contains only the static browser client for the Bloxly preview.

- `index.html`: platform interface
- `game.html`: browser-based 3D game client

The private application repository remains `talasimia/Bloxly`. No server source, database, secrets, or backend configuration is copied here.

## Important limitations

GitHub Pages serves static files only. Account registration/login, saved player data, creator publishing, purchases, messaging, leaderboards, and authoritative multiplayer require the private Node.js backend and are not available from this static preview by themselves.

The game client loads Three.js from jsDelivr, so an internet connection is required.

## Deploy

The GitHub Actions workflow publishes this repository to GitHub Pages after each push to `main`.

In repository Settings → Pages, select **GitHub Actions** as the build and deployment source.
