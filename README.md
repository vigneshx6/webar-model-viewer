# Web AR Model Viewer Sample

This is a simple WebAR project for Android and iPhone/iPad.

## Folder

Put your files here:

```text
assets/models/model.glb
assets/models/model.usdz
```

Use exactly these filenames unless you also update `index.html`.

## Which file is used?

- `model.glb`: used for normal 3D preview in the webpage and Android AR through Scene Viewer/WebXR.
- `model.usdz`: used for iPhone/iPad AR Quick Look.

For iPhone AR, you can also use a `.reality` file. If you use `model.reality`, change this line in `index.html`:

```html
ios-src="assets/models/model.usdz"
```

to:

```html
ios-src="assets/models/model.reality"
```

## Animated models

For Android/web preview, put an animated GLB as `model.glb`. The page has `autoplay`, so embedded animation tracks should play.

For iPhone/iPad AR, export the animated model as `model.usdz` or `model.reality`. Do not rely on iPhone AR to use the GLB directly.

## Running locally

Do not open `index.html` by double-clicking for final testing. Use a local server.

If Python is installed, open a terminal inside this folder and run:

```bash
python -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Phone testing

For easiest phone testing, upload this folder to any HTTPS hosting service, for example:

- Netlify
- Vercel
- GitHub Pages
- Your own web server with HTTPS

Android WebXR requires HTTPS. iPhone AR Quick Look should be tested in Safari.
