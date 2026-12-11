# Wayfarer

A gamified, dark-fantasy habit tracker that runs in your browser or on your phone. Complete habits and to-dos to earn gold and XP, level up, travel a looping road of 21 locations, and collect 32 pixel-art companions.

## Screenshots

<p align="center">
  <img src="screenshots/todo-dark.png" width="23%" alt="To-Do tab, dark theme">
  <img src="screenshots/shop.png" width="23%" alt="Companion shop">
  <img src="screenshots/pack.png" width="23%" alt="Pack with the equipped companion">
  <img src="screenshots/todo-light.png" width="23%" alt="To-Do tab, light theme">
</p>

## Features

- **To-Do, Habits and Lists** tabs, with drag-to-reorder (hold the ⠿ handle)
- **Levels with no cap**: each level moves you to the next location; from lap 2 onward the order of locations is shuffled
- **Shop and Pack**: buy and equip companions in 8 families (Slimes, Mimics, Flying Foxes, Candle Crows, Lynxes, Pups, Dracobaras, Shroom Deer)
- **Light and dark themes**
- **Works offline** (installable PWA), with no external requests: fonts and images are embedded
- **Export / import** your progress as a file

## Run it

It is a static site with no build step and no dependencies.

- **Locally:** open `index.html` in a browser. For install and offline support, serve the folder instead, e.g. `python3 -m http.server` and visit `http://localhost:8000`.
- **GitHub Pages:** in the repository go to *Settings → Pages*, choose *Deploy from a branch*, select `main` and `/ (root)`, and save. The app appears at `https://<your-username>.github.io/<repo-name>/`.
- **Any static host** (Netlify, etc.): upload the folder contents as they are.

## Install on a phone

Open the hosted page in Chrome on Android and use *Add to Home screen* / *Install app*.

## Your data

Progress is stored only in your browser (`localStorage`). Nothing is sent anywhere. Clearing site data erases it, so use **Export** now and then to keep a backup and **Import** to restore it.

## Notes for contributors

- Everything lives in `index.html` (markup, styles, script, embedded images and fonts).
- Bump `CACHE_NAME` in `sw.js` whenever `index.html` changes, otherwise installed copies keep serving the old version.

## Credits and licenses

- Code: [MIT License](LICENSE).
- Pixel-art images are original to this project and created in ChatGPT.
- Fonts, embedded in `index.html` (Latin subset) and licensed under the SIL Open Font License 1.1; license texts are in [`licenses/`](licenses): [Cinzel](https://fonts.google.com/specimen/Cinzel), [Spectral](https://fonts.google.com/specimen/Spectral), [Inter](https://rsms.me/inter/), [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P).
