# UFC — Backyard Octagon

A browser-based 3D ragdoll fighting showcase set in a backyard octagon.

## Run locally
Open `index.html` in a browser with an internet connection. Three.js and cannon-es are loaded from jsDelivr.

## Publish as a website
A GitHub Actions Pages workflow is included in `.github/workflows/pages.yml`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. Pushes to the default branch will then deploy the site. The public URL will be:
`https://tyronhuggins32-cmd.github.io/ufc/`

## Controls
- Drag to orbit the camera.
- Scroll or pinch to zoom.
- Start / pause the physics showcase; reset to reposition the fighters.
