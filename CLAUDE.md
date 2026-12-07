# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static website for SVKT Friesenberg, a women's sports club in Zürich (domain in `CNAME`: svkt-friesenberg.ch). Built with plain Jekyll 4.4 — no theme, no JS build, no tests. All site content is in **German (Swiss spelling: "ss" instead of "ß", «Guillemets», "Fr. 16.–" for prices)**; keep that style when editing text. Commit messages are also written in German.

## Commands

```sh
bundle install
bundle exec jekyll serve      # local dev at http://localhost:4000, live rebuild
bundle exec jekyll build      # output to _site/ (gitignored)
```

`_config.yml` changes need a server restart. Most of `_config.yml` is still the Jekyll scaffold defaults (title, email, etc. are unused placeholders).

## Structure

- **Layouts** (`_layouts/`): `startseite.html` (home page only, adds hero image + fixed H1) and `jede-seite.html` (every other page, renders `page.title` as H1). Both include `_includes/layout_head.html` (head, header with logo/mail icon, hamburger button) and contain the same inline hamburger-menu `<script>` — change both if you touch menu behaviour.
- **Navigation**: `_includes/layout_navigation.html` is the only menu (a toggled mobile-style menu used at all widths). New top-level pages must be added there manually.
- **Pages**: top-level `*.markdown` files are the main sections (`verein`, `sportangebote`, `kontakt`, `downloads`, `mitglieder-infos`). `seiten/*.markdown` are the individual offering/club pages. URLs come from each file's `permalink` front matter (e.g. `/aqua/`), not from the file path.
- **Offering pages** (`seiten/`) follow a common pattern: `<div class="grundtext">` with description, `{% include probetraining.md %}` (shared trial-training signup block linking to a Google Form), then day/`Zeit:`/`Ort:` blocks with a Google Maps link, a "Zurück zu Home" link, and `hero-image` photos from `assets/images/gruppen/`.
- **Home page tiles**: `index.markdown` contains hand-written `.kachel` divs (background image from `assets/images/kacheln/`, title, price line) grouped by Ressort. When adding/renaming an offering, update the tile in `index.markdown` **and** the list in `sportangebote.markdown`.
- **Probetraining link**: the Google Form URL appears in `_includes/probetraining.md` and is also hard-coded in `index.markdown` and `sportangebote.markdown`.
- **Styling**: `assets/css/style.css` is the only stylesheet in use (`style_alt.css` is unreferenced).
- **Asset paths**: always wrap URLs with `{{ '/path' | relative_url }}`, as existing pages do.
- `_posts/`, `about.markdown`, `404.html` are leftover Jekyll scaffolding.
