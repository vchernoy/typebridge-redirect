# typebridge-redirect

[TypeBridge](https://github.com/vchernoy/typebridge) moved from `typebridge.vchernoy.xyz` to **https://typebridge.net**. This repository serves the old address with GitHub Pages and forwards every visit, keeping the path, query and `#fragment`. That covers:

- share links (`/#doc=…`, `/read.html#doc=…`);
- embeds (`/embed.html#doc=…`);
- bookmarks.

`index.html` and `404.html` are the same page. GitHub Pages serves `404.html` for paths this repository doesn't have, so `/read.html`, `/embed.html` and `/editor.html` forward too.

## Moving local documents

Browsers keep TypeBridge documents and settings separately for each address, so typebridge.net cannot see what was saved on the old address.

On a visit that isn't a share link or an embed, this page loads `https://typebridge.net/migration/source.js` (built by the TypeBridge repository). That script offers to move this browser's documents, received links and settings to typebridge.net: browser to browser, with nothing uploaded. Until that script exists, or if it cannot load, the page simply forwards.

## Setup

1. Make this repository public. GitHub Pages on private repositories needs a paid plan.
2. **Settings → Pages**: Source **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. **Custom domain**: `typebridge.vchernoy.xyz` (the `CNAME` file already says so). Then **Enforce HTTPS** once the certificate is ready.
4. **DNS**: `typebridge.vchernoy.xyz` must be a `CNAME` to `vchernoy.github.io`. It already was for the old site.
