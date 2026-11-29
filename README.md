# Tri-An D. Nguyen's academic website

A static academic profile for research in economics and computer science (EconCS). Built using the supplied research résumé and portrait, with an academic layout inspired by [Xintong Wang's homepage](https://xintongemilywang.github.io/).

The public site is [triandnguyen.com](https://triandnguyen.com/), hosted by GitHub Pages from the root of the `main` branch in [Trian27/trian27.github.io](https://github.com/Trian27/trian27.github.io). The old address, `trian27.github.io`, redirects there.

## Preview locally

Open `index.html` directly in a browser. All site assets are local, and there is no build or installation step.

Alternatively, from this directory run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit `http://127.0.0.1:8000/`. Stop the server with Ctrl+C.

## Edit content

All text on the page is in `index.html`, in page order:

- Sidebar (`<aside class="profile">`): name, field, affiliation, contact links, research interests, and the learning-dynamics figure with its caption. It stays in view under the header on every non-phone window; when the window is too short to show all of it, its lower part (down to the figure) scrolls inside the sidebar; phones show the research interests and the figure under the profile, with the figure capped at its desktop size.
- About (`id="about"`): the bio.
- Recent updates: one `<li>` per update, newest first, with a `<time datetime="YYYY-MM">` date.
- Research (`id="research"`): Ongoing work (project, then "with" and names), Papers (title, authors, venue, and a "Paper" link to arXiv or a locally hosted PDF), and Technical reports (the RUFL competition report: its result and poster venue, then Report, Slides, and Video presentation links). Each entry's links sit on their own line under the venue, separated by " · ".
- Selected honors and awards (`id="honors"`) and Community (`id="community"`).

Text still to be supplied is wrapped in `<span class="fill-in">…</span>`, which shows a dashed outline. Replace the whole span with the real text or link. `python3 scripts/check_site.py` lists what is left.

Other files:

- `assets/styles.css`: typography, colors, and responsive layout.
- `assets/tree-nav.js`: draws the navigation tree and highlights the section in view. Add or rename a section by editing the links in the header `<ul>`; the tree follows. Text in a label wrapped in `<span class="nav-extra">` is hidden on phones, so "Honors & Awards" shows as "Honors" there.
- `assets/learning-dynamics.js`: draws the rock–paper–scissors simplex. Its caption is in `index.html`.
- `assets/profile.jpg`, `assets/Tri-An_D_Nguyen_CV.pdf`, `assets/ANL_2025_Certificate.pdf`, `assets/favicon.svg`: portrait, CV, ANL 2025 award certificate, and icon.
- `assets/anl2025-rufl-slides.pdf`: PDF export of the ANL 2025 RUFL talk slides (the same deck ANAC hosts as `.pptx`), so the CV can link slides that open in a browser.
- `assets/scalable-opponent-strategy-estimation.pdf`: non-anonymous preprint of the paper under review at TheWebConf 2027, in its extended arXiv layout, hosted here until it is on arXiv. It is built locally, unmodified, from the current Overleaf source; overwrite this file to update it, and replace the link with arXiv once posted.

The site uses system fonts and no analytics or external runtime dependencies. JavaScript only enhances the page: without it, every link and all text still work, the tree's edges are not drawn, and the learning-dynamics figure stays hidden. Research summaries and dates come from the supplied résumé. Public GitHub links were checked against [Trian27](https://github.com/Trian27); negotiation links come from the reference homepage. Both papers are described as **under review** (TheWebConf 2027, ICRA 2027), matching the CV, without claiming acceptance.

## Validate

Create the project environment once with `uv venv --no-python-downloads .venv`; the Python checks use only the standard library.

```sh
.venv/bin/python scripts/check_site.py            # links, anchors, headings, images; lists placeholders
.venv/bin/python scripts/check_site.py --strict   # before publishing: also fails while placeholders remain
.venv/bin/python -m unittest discover -s tests    # tests for the checker
node scripts/check_layout.mjs            # layout and behavior in headless Chrome
```

The layout check needs Node 20.12 or newer and a local Chrome. Copy `.env.example` to `.env` and set `CHROME_PATH`. It verifies the tree geometry (root under the middle initial, outer labels flush with the rule), section highlighting and the header fold (with the TDN monogram inside its box), that the sidebar name fits on one line on desktop and phones, that the sidebar stays in view in 900px and 720px tall windows (scrolling inside itself to reveal the figure) and fits whole in a 1320px one, the sidebar figure's placement, the phone layout, and the page with JavaScript disabled.

## Publish updates

GitHub Pages publishes from `main` and `/(root)`, with no custom deployment workflow. The empty `.nojekyll` file bypasses Jekyll processing. The `CNAME` file sets the custom domain. The domain is registered at Spaceship, and its DNS there points the apex at GitHub Pages' four A and four AAAA addresses and `www` at `trian27.github.io` (GitHub's [custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) lists them). Validate changes, commit them, and push to `origin main` to update the site. GitHub's [publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) describes this setup.

To update the CV, copy the PDF built by the CV project over `assets/Tri-An_D_Nguyen_CV.pdf`, keeping that filename, then commit and push that file. All existing CV links will continue to work.

`.env`, the virtual environment, preview screenshots, and local design notes are ignored by Git.
