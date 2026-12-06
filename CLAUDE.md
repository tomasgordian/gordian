# gordian

Personal static site for tomasgordian.com, hosted on GitHub Pages (`CNAME` = `tomasgordian.com`). Plain HTML/CSS, no build step.

## Layout

- `index.html`, `style.css`, `favicon.svg`, `og-image.png`: the main personal page. The Ruler project card links to `https://ruler.tomasgordian.com/`.
- `ruler-app/` and `ruler-app/privacy-policy/`: legacy URLs kept only as redirects to `ruler.tomasgordian.com`.

## Hosting constraints

- GitHub Pages cannot send HTTP 301/302 or custom headers. Redirects are `<meta http-equiv="refresh">` plus `location.replace(...)`, with a `rel=canonical` pointing at the new URL. Do not claim or promise a 301.
- The Ruler site (`ruler.tomasgordian.com`) is NOT in this repo. Its sitemap, canonical tags and content cannot be checked or changed from here.

## Search Console

- Search Console uses a Domain property `tomasgordian.com`, which covers `www` and `ruler.` subdomains.
- "Page with redirect" notices for `http://` and `www` variants of the root are expected and harmless. `/ruler-app/` redirecting is intentional.
- Keep the `/ruler-app/` redirect pages: the Play Store privacy policy link and old app versions may still point at them.
