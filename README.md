# PageTurn — UI/UX Milestone 2

A GitHub-ready static style-tile demo for a fictional college book-exchange experience.

## Included
- One user goal and two needs, explicitly labelled as fictional assumptions.
- Three colour roles with HEX values.
- One readable font: Inter.
- Normal and disabled button states.
- Text contrast examples and WCAG AA notes.
- Responsive HTML/CSS preview.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser.
3. Internet access is required to load the Google Font; the page falls back to Arial if unavailable.

## Required SVG worksheet
The supplied SVG worksheet was not included with the uploaded guide file. Add the actual worksheet to `assets/` and import it into Figma (or another SVG-compatible editor):
1. Keep an untouched copy of the original SVG.
2. Import a duplicate into your design editor.
3. Ungroup/edit the duplicate and complete the worksheet.
4. Export a view-only design link or PDF for the milestone submission.

## Design tokens

| Role | Colour | HEX | Use |
|---|---|---|---|
| Primary | Deep forest green | `#245B4A` | Primary actions and highlights |
| Background | Warm ivory | `#F7F5EF` | Page and section backgrounds |
| Accent | Soft terracotta | `#D98768` | Small highlights and details |

**Font:** Inter (Regular, Medium, Semi-bold, Bold).

## Contrast
- `#245B4A` on `#F7F5EF`: approximately 7.1:1 — WCAG AA pass for normal text.
- `#FFFFFF` on `#245B4A`: approximately 7.6:1 — WCAG AA pass for normal text.
- Disabled controls are exempt from WCAG text contrast requirements. Their disabled state should still be visually clear and should not rely on colour alone.

## Fictional user assumptions
**User goal:** Find a useful second-hand textbook by browsing listings, understanding the book details and requesting it through a simple process.

**Need 1:** Clear listing information, including title, condition, price and availability.

**Need 2:** A simple request process with clear next-step feedback.

These statements are exercise assumptions, not findings from user research.

## Suggested GitHub Pages deployment
1. Create a new GitHub repository and upload the contents of this folder.
2. Open **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and open the generated URL.

## Submission reminder
The milestone guide asks for a view-only design or exported PDF link. Treat this repository/demo as a companion source link unless your mentor explicitly accepts it as the primary deliverable. Test view-only access in a private browser window.
