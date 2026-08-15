# Ledger — a to-do dashboard

A single-file to-do dashboard styled like a hand-kept ledger book: entries, open/closed tallies, categories ("accounts"), priorities, due dates, and a rubber-stamp "Done" mark when you close a task. No build step, no dependencies to install, no backend — it's one `index.html` file that saves your tasks in the browser's `localStorage`.

## Run it locally

Just open `index.html` in any browser. That's it.

## Put it on GitHub Pages

1. Create a new repository on GitHub (e.g. `ledger`).
2. Add `index.html` to the root of the repo (drag-and-drop upload works fine, or use git):
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add ledger dashboard"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. Wait a minute or two, then your dashboard is live at:
   `https://<your-username>.github.io/<your-repo>/`

## Notes

- **Data is per-browser, per-device.** Tasks are stored in `localStorage`, so they won't sync across devices automatically. Use the **Export** button to download a JSON backup, and **Import** to load it back in (on the same device or a different one).
- **Categories** are free text — type any word (e.g. `Work`, `Personal`, `Errands`) and the dashboard assigns it a consistent color automatically.
- **No dependencies.** The only external resource is a Google Fonts stylesheet link for the typefaces (Fraunces, Source Serif 4, IBM Plex Mono). If you want a fully offline version, remove the `<link>` tags in the `<head>` and the fonts will fall back to system serif/mono fonts.
- Feel free to fork and restyle — the CSS custom properties at the top of the `<style>` block (`--paper`, `--ink`, `--green`, `--red`, `--gold`, etc.) control the whole palette.
