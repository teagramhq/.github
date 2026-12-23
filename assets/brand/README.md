# Teagram brand kit

## The mark

<img src="png/t-primary-256.png" width="128" alt="Teagram primary mark">

The **T**: the letter T whose stem ends in a speech-bubble tail. White on a tea-green gradient (`#3FD49A` to `#0E8A63`).

`t-primary` is Teagram's mark everywhere by default: the app icon, the logo inside the apps, notifications, the organization page and avatar, favicons, and anywhere else Teagram needs one mark.

## One-colour T

| Large | Small |
|---|---|
| <img src="png/t-mono-128.png" width="96" alt=""> | <img src="png/t-mono-small-48.png" width="96" alt=""> |
| `t-mono`: 32 px and up | `t-mono-small`: 16 to 22 px |
| QR code centres, the intro screen | Menu bar and system tray |

For places that show one colour only. Each is one white shape that the place tints; the PNGs are white on black. `t-mono` is the T of `t-primary`, unchanged. `t-mono-small` is drawn on a 16 px grid with heavier strokes. As a PNG it is used at 16 px or a whole multiple of it (the PNGs are 16 px at 1x, 2x and 3x): a larger slot, such as a 22 px menu bar, gets more clear space, not a scaled picture. Only a system tray that draws the SVG scales it, to its own size.

## Alternate colourways

| Night | Paper | Navy |
|---|---|---|
| <img src="png/t-night-128.png" width="96" alt=""> | <img src="png/t-paper-128.png" width="96" alt=""> | <img src="png/t-navy-128.png" width="96" alt=""> |
| Mint `#34D399` on `#172033` to `#0A0F1A` | Green `#0F7A57` on `#F7FAF8` to `#E3EEE8` | Sky `#7DD3FC` on `#1E3A5F` to `#0B1A2E` |
| Dark mode, developer pages | Light pages, print | Docs headers, slides |

## Icons a user can pick: happy mug

| Signal | Tea | Green | Sky |
|---|---|---|---|
| <img src="png/mug-signal-128.png" width="96" alt=""> | <img src="png/mug-tea-128.png" width="96" alt=""> | <img src="png/mug-green-128.png" width="96" alt=""> | <img src="png/mug-sky-128.png" width="96" alt=""> |

The mug is an app icon a user can pick in the desktop app's settings, and it appears nowhere else: not as a logo, an avatar, on a page or in docs. Signal, Green and Sky are offered there; Tea is no longer offered and stays here as a file. Never use a mug in orange.

## Files

- `svg/`: masters, 1024 x 1024. The colour marks have the rounded-square tile built in; the one-colour T has no tile.
- `png/<name>-<size>.png`: 16, 32, 64, 128, 256, 512 and 1024 px for the colour marks; 32 to 1024 px for `t-mono`; 16, 32 and 48 px for `t-mono-small`.

## Rules

- Keep the tile shape and the tail pointing down-left. Don't rotate, outline or recolour the T outside these colourways.
- Leave clear space around the tile of at least a quarter of its width, and around `t-mono` of at least the thickness of its bar. `t-mono-small` carries its own clear space: 1 px inside its 16 px box.
- Use the colour mark from 16 px up. A one-colour place takes `t-mono-small` below 32 px and `t-mono` from 32 px.
- Teagram is not affiliated with Telegram: never pair these marks with Telegram's logo, paper plane or blue circle.
