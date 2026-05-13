# Tap Rush

![HTML5](https://img.shields.io/badge/HTML5-Single%20File-orange)
![CSS3](https://img.shields.io/badge/CSS3-Responsive-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow)

Tap Rush is a fast, single-page browser game built with plain HTML, CSS, and JavaScript. Players must tap falling emoji targets before they hit the floor. Every successful tap increases the score, long streaks increase the combo multiplier, and one missed target ends the run instantly.

## Overview

This project is designed as a lightweight one-page game that runs directly in the browser with no frameworks, no package installation, and no build step.

## Features

- Single-file game implementation in `index.html`
- Responsive layout for desktop and mobile browsers
- Increasing difficulty as score rises
- Combo scoring system for longer streaks
- Best score saved in the browser using `localStorage`
- No external dependencies required

## How It Works

1. The player starts the game from the overlay screen.
2. Emoji targets begin falling from the top of the screen.
3. Each successful tap removes a target and increases the score.
4. Combo strength increases after repeated successful taps.
5. Spawn speed and fall speed increase as the score gets higher.
6. The game ends as soon as a target reaches the floor.

## How To Play

1. Open the game in your browser.
2. Click or tap **Start**.
3. Tap the falling emojis before they touch the bottom.
4. Keep tapping without missing to raise your combo.
5. Try to beat your saved best score.

## Installation

This project does not require npm, packages, or any build process.

### Option 1: Open The File Directly

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html`.
4. The game will open in your default browser.

### Option 2: Run In VS Code With Live Server

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Open this project folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html`.
5. Select **Open with Live Server**.

### Option 3: Run A Local Server With Python

If Python is installed on your system:

```bash
python -m http.server 8000
```

Then open this URL in your browser:

```text
http://localhost:8000
```

## Setup From GitHub

Replace the example repository URL with your real GitHub repository URL before publishing this README.

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

## Project Structure

```text
OnePageGame/
├── index.html
└── README.md
```

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript

## Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari
- Mobile browsers that support modern HTML5 and JavaScript

## Notes For Users

- The game is fully self-contained in `index.html`.
- Best-score data is stored locally in the browser.
- No internet connection is required after the files are downloaded.
- Refreshing the page restarts the current run.

## Publishing Notes

Before pushing this project to GitHub, update the following:

- Replace the sample clone URL with your actual repository URL.
- Add a license if you want others to reuse or modify the project.
- Optionally add a screenshot or gameplay GIF to make the repository page stronger.

## License

No license has been added yet. Choose a license such as MIT, Apache-2.0, or GPL if you want to define how others can use the project.