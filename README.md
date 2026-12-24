# VanoShelf for Overleaf

A Chrome extension that organizes your Overleaf projects page: sort projects by field, hide the ones you do not need, blur titles when someone can see your screen, and read in a sepia or night theme.

![Night theme](docs/night.jpg)

## Features

- **Fields**: give each project a field (Articles, Thesis, Teaching, or your own) and click a field to see only its projects.
- **By field view**: group the whole list into sections that open and close.
- **Hide projects** with the eye button. They stay in Overleaf, only this browser stops showing them.
- **Discreet mode** (`Alt+Shift+D`): hidden projects disappear completely and titles stay blurred until your cursor is on them.
- **Day, sepia and night themes**, with an optional warm filter for long sessions.
- **Backup**: export and import your fields and settings as one file.

| By field, sepia theme | Discreet mode |
|---|---|
| ![By field](docs/sepia-by-field.jpg) | ![Discreet mode](docs/discreet.jpg) |
| **Day theme** | **Toolbar popup** |
| ![Day theme](docs/day.jpg) | <img src="docs/popup.jpg" alt="Toolbar popup" width="300"> |

The screenshots use a demonstration page with invented projects.

## Install

1. Download this repository (**Code**, then **Download ZIP**) and unzip it.
2. Open `chrome://extensions` in Chrome, Edge or Brave.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the `extension` folder.
5. Open or reload `https://www.overleaf.com/project`.

The VanoShelf panel appears in the left column. To change the discreet mode shortcut, open `chrome://extensions/shortcuts`.

## Privacy

Everything is stored in your browser, on your computer. Nothing is sent to Overleaf or anywhere else, and your Overleaf projects are never modified. The extension asks for one permission, `storage`, to remember your fields.

## License

[MIT](LICENSE). VanoShelf is an independent project, not affiliated with Overleaf.
