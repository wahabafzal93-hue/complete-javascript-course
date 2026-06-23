# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the course material for Jonas Schmedtmann's **Complete JavaScript Course**. It is **not a single application** — it is a collection of ~18 independent, self-contained sections, each demonstrating JavaScript concepts and/or building a standalone project. The code is meant to match the videos exactly.

Per the README, the upstream project does **not accept pull requests** (it intentionally mirrors the video code); bug reports go through issues. Keep this in mind: changes here are for learning/experimentation, not for contributing back upstream.

## Repository structure

Each top-level folder is a course section, numbered `01-` through `18-`. The vast majority follow a `starter/` + `final/` convention:

- **`starter/`** — the incomplete code you begin a section with.
- **`final/`** — the completed code as shown in the videos. Use this to compare against when something doesn't work.

Sections fall into three structural tiers:

1. **Plain-script sections (01–14, 16)** — a single `index.html` that loads one `script.js` via `<script>`. No build step, no dependencies. Just open `index.html` in a browser. Some sections include extra scratch files (e.g. `15-Mapty/final/other.js`, `17`'s `clean.js` / `shoppingCart.js`).
2. **Mapty (15)** — a larger OOP project, still plain scripts, but architected as ES6 classes. Includes architecture/flowchart PNGs (`Mapty-architecture-*.png`, `Mapty-flowchart.png`) that document the intended design.
3. **Bundled projects (17, 18)** — real `npm` projects using **Parcel** as the bundler. These have a `package.json` and require `npm install` before running.

## Commands

There is **no repo-wide build, test, or lint setup** — there is no root `package.json`, no test framework, and no linter config. Commands are per-section and only the bundled sections (17, 18) have any.

For plain-script sections, "running" means opening the section's `index.html` in a browser (the course uses VS Code's Live Server extension).

For the two Parcel projects, `cd` into the relevant `final/` directory first:

```bash
# 17-Modern-JS-Modules-Tooling/final  and  18-forkify/final
npm install      # install dependencies (first time only)
npm start        # parcel dev server with hot reload (serves index.html)
npm run build    # production build
```

Note the two projects use **different major Parcel versions** (section 17 → Parcel 1.x, section 18 → Parcel 2.x), so their config and import syntax differ slightly (e.g. Parcel 2's `url:` import prefix in forkify's `View.js`). Don't assume one section's tooling behavior applies to the other.

## forkify (section 18) architecture

forkify is the capstone project and the only one with non-trivial architecture worth understanding before editing. It implements a clean **MVC pattern** with a **publisher–subscriber** wiring between the view layer and the controller. Source lives in `18-forkify/final/src/`.

- **`js/controller.js`** — the application entry point and the "subscriber" side. Each `control*` function orchestrates a user flow by calling into the model and then telling views to render. `init()` registers every controller function as a handler on the relevant view (`addHandler*`). Views never call controllers directly — they expose `addHandler*` methods that the controller subscribes to.
- **`js/model.js`** — all application state and business logic, centered on a single exported `state` object (recipe, search, bookmarks). Handles API access and `localStorage` persistence. Views never touch the model; only the controller does.
- **`js/views/View.js`** — the base class every view extends. It owns the shared rendering machinery: `render()`, a DOM-diffing `update()` (only patches changed text/attributes rather than re-rendering), `renderSpinner()`, `renderError()`, `renderMessage()`, and `_clear()`. Subclasses (`recipeView`, `searchView`, `resultsView`, `paginationView`, `bookmarksView`, `addRecipeView`, `previewView`) implement `_generateMarkup()` and define `_parentElement`. Most views are exported as **singletons** (a single instance, default-exported).
- **`js/helpers.js`** — shared utilities (e.g. timeout-wrapped fetch).
- **`js/config.js`** — all tunable constants and the API base URL live here (`API_URL`, `TIMEOUT_SEC`, `RES_PER_PAGE`, `MODAL_CLOSE_SEC`, and a `KEY` placeholder). Put configuration here rather than hardcoding it elsewhere.
- **`src/sass/`** — SCSS styles compiled by Parcel, organized as partials (`_base`, `_components`, `_header`, etc.) imported from `main.scss`.

The data flow for any feature is: **view event → controller `control*` → `model` updates `state` → controller calls `view.render`/`view.update`**.

## Conventions

- Code is intentionally pedagogical and incremental — later sections build on concepts from earlier ones, and `final/` is the canonical reference for what a section's code should look like.
- Modern sections use ES6 modules (`import`/`export`); plain-script sections use global `<script>` loading. Match the style already present in the section you're editing.
- When fixing or extending a section, mirror its existing structure (e.g. for forkify, add logic to the model, presentation to a view, and orchestration to the controller — don't collapse these layers).
</content>
</invoke>
