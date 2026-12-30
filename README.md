# Multi-Character Motion Studio

A mobile-first, browser-based MVP for preparing independent character layers from one image.

## What it does
- Loads an image locally in the browser.
- Lets you trace each character with a polygon.
- Exports each character as a transparent PNG.
- Creates a separate image-to-video prompt for every cutout.
- Links to Wan 2.2 Animate for the actual motion-generation step.

## Important limitation
This MVP does **not** run Wan 2.2 inside GitHub Pages or ChatGPT. Video generation requires a separate hosted GPU service or a local GPU. The page prepares transparent character layers and prompts; upload each layer to a compatible image-to-video service and composite the resulting clips over the original background.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages using the included workflow.

## Privacy
Image processing happens in the browser. The selected image is not uploaded by this page.
