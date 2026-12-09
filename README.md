# Unit Converter

Converts a number between metric and imperial units for length, volume and mass, in both directions at once. It's built with plain HTML, CSS and JavaScript: no frameworks, no dependencies and no build step.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://precious-bonbon-converter.netlify.app/)

[Live demo](https://precious-bonbon-converter.netlify.app/) · [Features](#features) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Contributing](#contributing) · [License](#license)

**▶ [Try it live at precious-bonbon-converter.netlify.app](https://precious-bonbon-converter.netlify.app/)**. There's nothing to install: open the link and start converting.

[![The Unit Converter with a purple input panel and three dark result cards](docs/screenshot.png)](https://precious-bonbon-converter.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Conversions](#conversions)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Customisation](#customisation)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- **One input, six conversions:** enter a number once and see length, volume and mass converted both ways.
- **Two-way results:** each card shows metric → imperial and imperial → metric side by side.
- **Keyboard friendly:** press `Enter` in the input instead of clicking **Convert**.
- **Consistent precision:** results are rounded to three decimal places.
- **Zero dependencies:** three static files. It runs anywhere that can serve HTML.

## Conversions

| Category | Units                  | Factor used                 |
| -------- | ---------------------- | --------------------------- |
| Length   | meters ↔ feet          | 1 m = 3.28084 ft            |
| Volume   | liters ↔ US gallons    | 1 L = 0.264172 US gal       |
| Mass     | kilograms ↔ pounds     | 1 kg = 2.20462 lb           |

For example, entering `20` shows `20 meters = 65.617 feet | 20 feet = 6.096 meters`.

## Getting started

### Prerequisites

- A current web browser.
- Optional: [Python 3](https://www.python.org/) or [Node.js](https://nodejs.org/), if you want to run a local web server.

### Installation

```bash
git clone https://github.com/vincentmacode/Unit-Converter.git
cd Unit-Converter
```

There is nothing to install.

### Running locally

Open `index.html` directly in your browser, or serve the folder:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000> for Python, or the URL that `serve` prints.

## Usage

Open the [live demo](https://precious-bonbon-converter.netlify.app/), or run it locally (see [Getting started](#getting-started)). Then:

1. Type a number into the box at the top.
2. Click **Convert** or press `Enter`.
3. Read the results in the Length, Volume and Mass cards.

If the box is empty or doesn't hold a number, the results stay as they are.

## Project structure

```text
Unit-Converter/
├── index.html        # Markup: the input panel and the three result cards
├── styles.css        # Layout and colours
├── script.js         # Conversion factors and logic
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

`script.js` defines one conversion factor per category: `meterToFeet`, `literToGallon` and `kilogramToPound`.

When you click **Convert** or press `Enter`, `convertUnits()`:

1. reads the input with `parseFloat` and stops if it isn't a number
2. multiplies by the factor for metric → imperial, and divides by it for imperial → metric
3. rounds each result with `toFixed(3)` and writes it to the matching card with `textContent`

## Customisation

To add a category, such as temperature or distance:

1. Add a card to `index.html` with an `<h2>` and a `<p id="results-4">`.
2. In `script.js`, add a factor (or a formula, for temperature), select the new element and fill it inside `convertUnits()`.

## Deployment

The app is deployed on **Netlify** at <https://precious-bonbon-converter.netlify.app/>.

The app is fully static, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages.

**To host your own copy on GitHub Pages:**

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/Unit-Converter/`.

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Make the layout responsive. The panels are a fixed 550px wide, so they overflow on phones.
- [ ] Show a hint when the input is empty or invalid.
- [ ] Convert as you type, without needing the button.
- [ ] Add a label to the input for screen readers.
- [ ] Add more categories, such as temperature and speed.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the project dependency-free, and check your conversion factors against a reliable source.

## License

This project is licensed under the [MIT License](LICENSE).
