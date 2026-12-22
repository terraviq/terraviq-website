TERRAVIQ service card image fix

This package fixes the broken image paths shown in your screenshot.
It uses the four exact crops from your reference image and places the image files
in the repository root, so the HTML references them directly (no assets folder needed).

In GitHub, replace:
- index.html
- styles.css

Then upload these four image files to the SAME repository root (same level as index.html):
- surveying-geomatics.webp
- gis-spatial-analytics.webp
- remote-sensing.webp
- 3d-mapping-modelling.webp

Do not put these four images inside an assets folder for this version.
Commit the changes. Cloudflare Pages will redeploy automatically.
