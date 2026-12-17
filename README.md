# venancekomu03-hub.github.io

Personal website of **Venance Komu**, mathematics and electrical engineering student at Alfred University (computer science minor), focused on quantitative trading and research.

**Live:** https://venancekomu03-hub.github.io

![Hero section: the name VENANCE KOMU over 64 Monte Carlo price paths with their 5th–95th percentile band, above a ticker of real figures](.github/preview.jpg)

## What's in it

- **Hero** with 64 Monte Carlo price paths (geometric Brownian motion, σ = 20%) drawn on a canvas, with their 5th–95th percentile band and median. Hovering reads off the distribution at that point in time. A variable font whose letters thicken and narrow as the pointer gets close.
- **Ticker tape** of real figures: GPA, SAT Math, Monte Carlo runs, detection mAP, gallium recovery and purity.
- **About** with a photo and a recruiter snapshot: focus, studies, toolkit, now and before, and the résumé.
- **Experience** as rows that start open (each can be collapsed), with a small animated preview that follows the cursor.
- **Research**: the gallium poster, photos from the presentation, and its results.
- **Projects** in a pinned section where scrolling down, or swiping sideways on a trackpad, moves the cards sideways.
- **Generated artwork** for each project (a slippage-vs-order-size chart drawn from the order-book engine's own `slippage.csv`, a circuit board whose components get boxed as they are detected, an illustrative XRF spectrum, a battery bank, a KNN plot), built as SVG in JavaScript.
- **Contact** over a photo of the Statue of Liberty.
- Page colour that changes with the section, a full-screen menu, a custom cursor, and magnetic buttons.

Every animation is skipped for visitors who have *reduce motion* turned on, and the content is fully readable without JavaScript.

## Stack

Plain HTML, CSS and JavaScript, with no frameworks or build step. Type is [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque), with [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for figures. Developed and debugged with GitHub Copilot CLI and Claude Code, and hosted on GitHub Pages.

```
index.html   page content
styles.css   layout, theme and animation
script.js    interactions and generated artwork
assets/      résumé PDF, and photos in assets/img/
```

## Run locally

Open `index.html` in a browser. Nothing to install.

---

The accent violet is gallium's 417 nm spectral line, a nod to my research on secondary sources of gallium.
