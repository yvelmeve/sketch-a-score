# sketch-a-score

Static site, no build step. Everything is in this folder.

## Files
- index.html — the whole app
- manifest.webmanifest, sw.js, icon-*.png, apple-touch-icon.png, favicon.svg — "install as app" + offline
- mp4-muxer.js — third-party library for video export (mp4-muxer 5.2.1, MIT)
- og.png — link-preview image
- robots.txt

## Deploy (pick one)
- Netlify: app.netlify.com/drop, drag this folder in.
- Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets, drag this folder in.
- GitHub Pages: put the files in a repo, Settings > Pages > Deploy from branch.

## After deploying
- Custom domain: add it in your host's dashboard and follow its DNS instructions. HTTPS is automatic. Then update the site address in index.html in two places: the og:image line and the SITE constant (used for share links).

## Note
The page must be served over https (or localhost) for audio, install-as-app and offline to work. Opening index.html straight from disk will draw and play but won't install.
