# Velvet Arcade — Chess

A responsive 2D chess game with a dark purple arcade-style interface.

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Make sure you have an internet connection: the page loads `chess.js` from cdnjs and Google Fonts from Google Fonts.

No npm install or build step is required.

## Features
- Randomly assigns the player White or Black.
- Random legal opening move for a different start to each match.
- Play against a simple material-and-position AI.
- Legal move highlighting, move history, quick tips and check status.
- Victory/draw/FAILED result screen; browser speech synthesis announces a loss.
- Responsive 2D board for desktop and mobile.

## Notes
This is a casual opponent, not a grandmaster engine. Promotion is currently automatic to a queen. For fully offline play, download and include a local copy of chess.js instead of the CDN script in `index.html`.
