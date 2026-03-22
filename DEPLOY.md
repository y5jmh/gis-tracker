# How to deploy your GIS Tracker as a PWA

## Option 1: GitHub Pages (Recommended — Free, permanent)

1. Go to https://github.com and create a free account if you don't have one
2. Click "New repository" — name it `gis-tracker`, set it to Public
3. Upload all files in this folder (index.html, manifest.json, sw.js, icons/)
4. Go to Settings → Pages → Source: "Deploy from branch" → main → / (root)
5. Your app will be live at: https://YOUR-USERNAME.github.io/gis-tracker

To install on Android:
- Open the URL in Chrome
- Tap the "Install" banner, or tap ⋮ menu → "Add to Home screen"
- It will appear on your home screen like a native app

## Option 2: Netlify (Even easier — drag and drop)

1. Go to https://netlify.com and sign up free
2. Drag the entire gis-tracker folder onto the Netlify deploy area
3. You get a URL instantly (e.g. https://random-name.netlify.app)
4. You can set a custom subdomain in settings

## Icons

You need to add two icon files to the icons/ folder:
- icons/icon-192.png (192x192px)
- icons/icon-512.png (512x512px)

You can generate these from any image at https://realfavicongenerator.net
Or use a simple green map pin image — anything works.

## Notes

- Your progress (ticked milestones, notes) is saved in the browser's localStorage on your device
- The AI Advisor requires an internet connection to work
- The rest of the app works fully offline once installed
