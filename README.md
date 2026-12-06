<h1 align="center">edu-solidcraft</h1>

<p align="center">
  <b>Step-by-step lessons of parametric 3D modelling in a real CAD editor, for grades 9–11.</b><br>
  Sketches, dimensions, extrusion and the history of operations in <a href="https://github.com/tangency-labs/solidcraft">SolidCraft</a>, with a lesson card that checks every step.
</p>

<p align="center">
  <a href="https://github.com/zavada123/edu-solidcraft/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/zavada123/edu-solidcraft/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg"></a>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES_modules-f7df1e?logo=javascript&logoColor=black">
  <img alt="SolidCraft 0.44.1" src="https://img.shields.io/badge/SolidCraft-0.44.1-555">
</p>

<p align="center">
  <a href="https://eduprostir.com/solidcraft/"><b>On EduProstir</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#write-a-lesson">Write a lesson</a> ·
  <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="edu-solidcraft: the SolidCraft editor with the Circle button highlighted and the lesson card «Урок 2. Перший ескіз: підставка під чашку»" width="800">
</p>

## Why

Engineers draw parts in parametric CAD: a sketch with dimensions, an extrusion, a history that you can change later. A real CAD editor shows hundreds of buttons at once, and a student in grade 9 does not know where to start. The teacher also cannot see if the model has the correct size.

`edu-solidcraft` opens the real editor and guides the student one step at a time. It hides the ribbon tabs and the keys that the lesson does not need, puts a frame around the button to press, and checks the model itself: the sizes, the volume, whether the sketch is fully defined.

The student-facing interface is in Ukrainian. It was built for [EduProstir](https://eduprostir.com) (the trainer «Інженерне 3D» on `/solidcraft/`).

## Features

- **A real CAD editor**, not a copy: the official browser build of SolidCraft, unchanged (WebGPU, or WebGL2 for old video cards).
- **Only the tools of the lesson:** hidden ribbon tabs, shortcut keys of other commands turned off, AI features off.
- **A frame on the next button**, drawn over the editor from the button coordinates that SolidCraft gives.
- **Automatic checks** of each step: camera turned or back home, a command dialog open, a sketch with the given curves, a fully defined sketch, a dimension value, a feature in the history, body sizes in millimetres (in any orientation) and volume, a number that the student measured.
- **Lessons are data:** a new lesson is a JSON file, no code.
- **Solved lessons in the account:** a signed-in student on the site keeps the list of solved lessons, and the teacher of the class sees it.

### Lessons

| # | Lesson | Steps |
|---|---|---|
| 1 | Урок 1. Знайомство з редактором | 4 |
| 2 | Урок 2. Перший ескіз: підставка під чашку | 6 |

## How it works

- `web/app/` is the **official browser build of SolidCraft without changes**, the archive from the release of its authors (version and sha256 in `solidcraft.env`). It is not in git: `tools/fetch-solidcraft.sh` downloads the archive and checks it.
- The page opens the editor in an iframe as `app/?embed=editor` from the same domain and controls it through the official JS API `window.solidcraft` ([browser-api.md](https://github.com/tangency-labs/solidcraft/blob/main/docs/browser-api.md)):
  - `ui.prefs`: Ukrainian language, hidden tabs (`hidden_toolbar_tabs`), AI features off;
  - `ui.shortcut`: removes the shortcut keys of commands that are not in the lesson;
  - `ui.handles`: button coordinates, to draw the highlight frame over the editor;
  - `inspect({measure: true})`, `ui.camera`, `ui.inspect`: the model state for the step check.

  In the `embed=editor` mode SolidCraft stores nothing in the browser, so the lesson settings apply only in this tab.
- `web/js/` is our code: `checks.js` (step checks, pure functions), `coach.js` (the lesson flow), `highlight.js` (the frame), `editor.js` (the bridge to the API), `solved.js` (solved lessons in the account, as in «3D-майстерня»).

## Usage

```bash
tools/fetch-solidcraft.sh   # the official SolidCraft into web/app/
node tools/serve.mjs        # http://localhost:8791/solidcraft/
```

Serve `web/` as static files under any path. Page addresses:

| Address | Opens |
|---|---|
| `?lesson=<id>` | a lesson |
| `?lesson=<id>&step=N` | a lesson from step N |
| `?lesson=free` | free mode, the editor without a lesson |
| `&webgl` | WebGL2 instead of WebGPU, for old video cards |

## Write a lesson

A lesson is a file in `web/lessons/` and a line in `web/lessons/index.json`. Each step has the task text, an optional hint, a check and the buttons to highlight (names from `ui.handles`). The check types are described at the top of `web/js/checks.js`.

```json
{
  "title": "Урок 1. Знайомство з редактором",
  "tabs": ["MODEL", "INSPECT"],
  "keys": ["inspect.measure"],
  "setup": [{ "command": "solid.box", "params": { "length": 60, "width": 40, "height": 25 } }],
  "steps": [
    {
      "task": "Відкрий вкладку **Перевірка** і натисни **Виміряти**.",
      "check": { "type": "dialog_open", "command": "inspect.measure" },
      "highlight": ["tab:INSPECT", "toolbar:inspect.measure"]
    },
    {
      "task": "Клацни по вертикальному ребру бруска. Яка висота бруска в міліметрах?",
      "check": { "type": "answer", "value": 25, "tolerance": 0.5, "unit": "мм" }
    }
  ]
}
```

Check types: `camera_rotated`, `camera_home`, `sketch_active`, `sketch_curves`, `sketch_defined`, `dimension_value`, `sketch_finished`, `dialog_open`, `feature`, `body`, `answer` and `all` (all sub-checks must pass).

Text markup: `**Коло**` is a button or field name, `[k]Ctrl+Z[/k]` is a key. Lesson text never goes into `innerHTML`.

## Development

```bash
npm test                    # step checks, lesson format, text markup
node tools/e2e.mjs          # runs every lesson in Chromium (Playwright), screenshots in shots/
```

To update SolidCraft, put the new version and the sha256 of its archive in `solidcraft.env`, then run `tools/e2e.mjs` to check all lessons.

## License

Our code is [Apache-2.0](LICENSE). SolidCraft is MIT or Apache-2.0, and its name, logo and the look of its interface are under the [SolidCraft brand licence](https://github.com/tangency-labs/solidcraft/blob/main/LICENSE-BRAND). For this reason we do not change the SolidCraft build and do all the teaching from the outside, through its API. Details: [NOTICE.md](NOTICE.md).
