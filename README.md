# zachkr05.github.io

[![pages-build-deployment](https://github.com/zachkr05/zachkr05.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/zachkr05/zachkr05.github.io/actions/workflows/pages/pages-build-deployment)

Source for my personal website, **[zachkr05.github.io](https://zachkr05.github.io)**.

I'm Zachariah Risheq, an MS student in Computer Science at the University of Virginia and a researcher in the LIVE Lab, advised by Prof. Yen-Ling Kuo. I work on theory of mind, vision-language-action models, and world models.

The site is built with [Jekyll](https://jekyllrb.com/) on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template. GitHub Pages rebuilds and publishes it from `master` on every push.

## Site map

| Page | URL | Source |
| --- | --- | --- |
| About (home) | [`/`](https://zachkr05.github.io/) | `_pages/about.md` |
| Research | [`/research/`](https://zachkr05.github.io/research/) | `_pages/research.md`, with the proposal PDF at `files/nsf-grfp-research-proposal.pdf` |
| Publications | [`/publications/`](https://zachkr05.github.io/publications/) | one file per paper in `_publications/` |
| Projects | [`/projects/`](https://zachkr05.github.io/projects/) | one file per project in `_projects/`; the Sutton & Barto chapter pages are `_pages/rl-algorithms-chapter-2.md` and `_pages/rl-algorithms-chapter-3.md` |
| GuidAR | [`/portfolio/guidar-ar-diffusion-costmaps/`](https://zachkr05.github.io/portfolio/guidar-ar-diffusion-costmaps/) | `_portfolio/guidar-ar-diffusion-costmaps.md` |
| Blog | [`/blog/`](https://zachkr05.github.io/blog/) | posts in `_posts/`, drafts in `_drafts/` |
| News | [`/news/`](https://zachkr05.github.io/news/) | `_data/news.yml` |
| CV, Resume | Overleaf | the two links in `_data/navigation.yml` |
| Sidebar and site settings | every page | `_config.yml` |
| Menu | every page | `_data/navigation.yml` |

Two on-site CVs exist but aren't in the menu: [`/cv/`](https://zachkr05.github.io/cv/) is written in `_pages/cv.md`, and [`/cv-json/`](https://zachkr05.github.io/cv-json/) is rendered from `_data/cv.json`. Images (avatar, favicons) live in `images/`, and downloadable files live in `files/`.

## Common updates

### Add a news item

Add an entry to the top of `_data/news.yml`; the list runs newest first.

```yaml
- date: "Jan 2027"
  category: "Publication"   # Position, Publication, Education, Service, Honor, or Award
  title: "One-line headline"
  link: "/publication/2027-01-15-paper-name"   # optional; a site path or a full URL
  body: "Optional one- or two-sentence summary."
```

`category` sets the badge color; any other value shows up grey.

The **Currently** list on the home page is typed by hand in `_pages/about.md` and doesn't read `_data/news.yml`, so add major items there as well.

### Add a publication

Create `_publications/YYYY-MM-DD-paper-name.md`:

```markdown
---
title: "Paper Title"
collection: publications
category: conferences        # conferences, manuscripts, or theses
permalink: /publication/YYYY-MM-DD-paper-name
excerpt: "One or two sentences shown on the Publications page."
date: YYYY-MM-DD
venue: "Conference or Journal Name"
paperurl: "https://arxiv.org/abs/XXXX.XXXXX"
citation: 'Z. Risheq and A. Coauthor. (YYYY). "Paper Title." <i>Venue</i>.'
---

Abstract or a short description, in Markdown.
```

- `category` has to match a key under `publication_category` in `_config.yml`. A paper with any other category is silently left off the Publications page. To start a new section (workshop papers, say), add a key there.
- `slidesurl` and `bibtexurl` are optional and add download links. `link` makes the title open another page instead; the GuidAR thesis uses it to point at its project page.
- Every publication is also listed on `/cv/` automatically.
- To generate several at once from a TSV or BibTeX file, use the scripts in `markdown_generator/` (its TSVs still hold the template's sample rows).

### Add a project

Create `_projects/project-name.md`; it's served at `/projects/project-name/`.

```markdown
---
title: "Project Name"
excerpt: "One sentence shown on the Projects page."
collection: projects
---

What it does, what you built, and a link to the code.
```

Projects are listed in filename order. To embed a YouTube demo, copy the `demo-grid` block and its `<style>` from `_projects/gold-rush.md`.

Research projects with their own write-up, like GuidAR, go in `_portfolio/` instead, with the same front matter but `collection: portfolio`. They're listed under "Research projects" on `/cv/`, but no portfolio page is in the menu, so link to them from a news item or a publication's `link`.

### Write a blog post

Start from `_drafts/example-post.md`, which shows the format. Drafts stay off the live site; preview them with `bundle exec jekyll serve --drafts`. To publish, move the file to `_posts/YYYY-MM-DD-post-name.md` (create `_posts/` the first time). It shows up on the Blog page and is served at `/blog/YYYY/post-name/`.

### Change the sidebar, bio, or menu

- **Sidebar:** name, bio, location, email, and social links are in the `author:` block of `_config.yml`. A blank field hides its icon. The avatar is a file in `images/` (currently `oldpfp.jpeg`).
- **Site description:** `description` at the top of `_config.yml` is the summary that search engines and link previews show for any page that doesn't set its own.
- **Menu:** `_data/navigation.yml`, including the Overleaf CV and Resume links. Entries for Talks, Teaching, and the on-site CV are already there, commented out; Talks and Teaching also need files in `_talks/` or `_teaching/`.

Jekyll doesn't reload `_config.yml` while serving, so restart the server after editing it.

### Link a file

Anything in `files/` is served at `https://zachkr05.github.io/files/<name>`. From a page, link it the way `_pages/research.md` links the proposal:

```markdown
[Read the proposal (PDF)]({{ '/files/nsf-grfp-research-proposal.pdf' | relative_url }})
```

## Run it locally

With Ruby (version in `.ruby-version`), Bundler, and Node.js installed:

```bash
bundle config set --local path 'vendor/bundle'   # optional: keep gems inside the repo
bundle install
bundle exec jekyll serve -l -H localhost          # serves http://localhost:4000
```

The server rebuilds pages as you save them. If `bundle install` fails, delete `Gemfile.lock` and run it again.

To install the prerequisites on Ubuntu or WSL, run `sudo apt install ruby-dev ruby-bundler nodejs build-essential`. On macOS, run `brew install ruby node`, then `gem install bundler`.

Without Ruby, `docker compose up` builds the container from `Dockerfile` and serves the site at http://localhost:4000. In VS Code, **Reopen in Container** uses the same setup through `.devcontainer/`.

If you edit anything under `assets/js/`, rebuild the bundled script with `npm install && npm run build:js`.

## Deploy

Push to `master`. GitHub Pages rebuilds the site, and the change goes live within a few minutes. The badge at the top shows the last build. If a change doesn't appear, the failed run under **Actions → pages-build-deployment** has the error, which is usually a YAML mistake in front matter or in `_data/`.

## Credits

Built on [Academic Pages](https://github.com/academicpages/academicpages.github.io), which was forked from the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme by Michael Rose. The theme code is released under the MIT License (see [`LICENSE`](LICENSE)). The site's text, images, and documents are © Zachariah Risheq.
