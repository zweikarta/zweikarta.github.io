# zweikarta.com

Static site for the Zweikarta studio and its apps. Plain HTML and CSS, no build step. The only third-party code is Google Analytics, loaded by `assets/consent.js` only after the visitor clicks "Allow analytics". The invite and 404 pages never load it, because their URLs can carry invite codes.

## Pages
| URL | File |
|---|---|
| `/` | `index.html` (studio page) |
| `/geldspace/` | `geldspace/index.html` |
| `/geldspace/net-worth/` | `geldspace/net-worth/index.html` (net worth page: add shared numbers, see where you stand; the numbers are never saved or sent) |
| `/geldspace/privacy/` | `geldspace/privacy/index.html` (Play Console privacy policy URL) |
| `/geldspace/delete/` | `geldspace/delete/index.html` (Play Console account deletion URL) |
| `/imprint/` | `imprint/index.html` (Impressum, § 5 DDG) |
| `/privacy/` | `privacy/index.html` (privacy notice for the website itself) |
| `/blog/` | `blog/` (generated, see Blog below) |

A new app gets a folder `/<app>/` with its own `privacy/` and, if it has accounts, `delete/`.

## Blog
Posts are Markdown files in `content/blog/<slug>.md`, with images in `assets/blog/<slug>/`. Run `python3 tools/build_blog.py` (no dependencies) to write `blog/<slug>/index.html`, `blog/index.html`, `blog/feed.xml` and the blog entries in `sitemap.xml`, then commit the output. Before building, run `python3 tools/optimize_images.py` (needs Pillow) to make WebP copies of new images; the build serves them with srcset. The front matter and the supported Markdown are described at the top of the script.

## Analytics
Google Analytics 4 runs only with consent. The measurement ID is `GA_ID` at the top of `assets/consent.js`; if it is set back to the placeholder `G-XXXXXXXXXX`, the script does nothing. A new page gets `<script src=".../assets/consent.js" defer></script>` in its head. If analytics changes, update `privacy/index.html` too.

Events (only with consent): `store_click` on any store link (consent.js, `campaign` = the link's `ct` / `utm_campaign`). The net worth page also sends `networth_start` (first number typed) and `networth_lift` (pressed "Lift the fog", with `items_filled` 0–7 and `currency`), once per visit, never amounts, and nothing in `?demo=1`. Its store links use campaign `geldspace-networth`. The Coast FIRE post sends `coast_start` (first number typed) and the annual money meeting post `agenda_print` (pressed "Print the agenda"), never amounts. The net worth page moves the consent banner to the top so it doesn't cover the input.

## SEO
Each page has a canonical link and Open Graph tags; the home page also has Organization and WebSite structured data. When you add or change a page, add it to `sitemap.xml` (with a new `lastmod`). Link preview images (1200×630) are in `assets/og/`: `studio.jpg` for studio and legal pages, `geldspace.jpg` for GeldSpace pages. Pages that should stay out of search, like the invite page and the 404, carry `<meta name="robots" content="noindex">`.

## Keep in mind
1. Get the GeldSpace privacy policy reviewed by a lawyer (see `play-console/privacy-policy.md` for open assumptions A1-A8).
2. The GeldSpace privacy text comes from `play-console/privacy-policy.md`. Change both together so the website and the Play forms stay consistent.

## Hosting on GitHub Pages (free)
1. Create a **public** repo in the zweikarta organisation, e.g. `zweikarta/zweikarta.github.io`, and put these files at its root (`CNAME` and `.nojekyll` included).
2. Verify the domain first: GitHub organisation Settings › Pages › Add a domain, then add the TXT record it shows at your registrar.
3. Repo Settings › Pages: deploy from branch `main`, folder `/ (root)`. Custom domain: `zweikarta.com`.
4. At GoDaddy (Domain Portfolio › zweikarta.com › DNS), first delete the default `A @ Parked` record and the default `CNAME www` record, then add:
   - `A` for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `AAAA` for `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - `CNAME` for `www`: `zweikarta.github.io`
5. Once the certificate is issued, tick **Enforce HTTPS**.

Source: GitHub Docs, "Managing a custom domain for your GitHub Pages site".

## Email: hello@zweikarta.com → zweikarta.dev@gmail.com (free)
Using Forward Email's free plan. Add at GoDaddy DNS:
- `MX` `@` priority 0: `mx1.forwardemail.net`
- `MX` `@` priority 0: `mx2.forwardemail.net`
- `TXT` `@`: `forward-email=hello:zweikarta.dev@gmail.com`

Note: on the free plan the TXT record is public, so the Gmail address can be looked up. Delete any other MX records GoDaddy added.

## GeldSpace screens
`assets/geldspace/*.png` are screenshots of the app's next version (2.0.0) with made-up example data, in a neutral phone frame (592 x 1276, transparent corners): home-mine, home-ours, monthly. The blog posts use copies (`ours.png`, `monthly.png` plus WebP). When 2.0 is in the stores, remove the "next version" notes (`shot-note` in `index.html` and `geldspace/index.html`, and the line in `tools/build_blog.py`).

## Fonts
Bricolage Grotesque (SIL Open Font License, `assets/fonts/OFL.txt`) is self-hosted in `assets/fonts/`, so the site makes no requests to Google Fonts. The GeldSpace net worth page uses the same Bricolage files from an inline `@font-face`. `assets/geldspace/icon.svg` is the GeldSpace app icon (BRD-01) as SVG. Home and GeldSpace pages use `assets/studio.css`; legal pages use `assets/site.css`.
