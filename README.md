# Scratchle

A scratchpad for 5-, 6- and 7-letter word games. It keeps track of what you know and what you suspect, letter by letter and spot by spot. It never suggests words.

It's a static site with no build step and no server code. Boards are saved in each visitor's own browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `words.txt` | 5-7 letter words from the public-domain [ENABLE](https://github.com/dolph/dictionary) list, used only to flag complete words that probably aren't real |
| `manifest.webmanifest` | Name, colors and icons for installing to a phone's home screen |
| `sw.js` | Offline support (keeps the page and word list on the device) |
| `icons/` | App icons |
| `CNAME` | The custom domain GitHub Pages serves this from (added once a domain is set up) |

## Running it locally

Opening `index.html` directly works, but the word check and offline support need a web server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

GitHub Pages serves the repository root from the `main` branch. Push to `main` and the site updates within a minute or two.

When you change the list of files in `sw.js`, bump its `CACHE` name so installed copies pick up the change.
