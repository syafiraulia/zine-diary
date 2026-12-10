# zine diary

A quiet journaling page that turns how your day felt into a small zine you can share.

You write an honest entry. Claude rewrites it as a title, a few short lines and a quote. The rewrite describes the feeling through weather, rooms, light and everyday objects, and never names a diagnosis, person or event. The text is laid out as a visual in square (1:1, feed) and story (9:16, Instagram Story / TikTok) formats, and downloads as a PNG.

**Live:** https://syafiraulia.github.io/zine-diary/

## Styles

| Style | Looks like |
| --- | --- |
| macOS | a notes window on a desktop, with a sticky note and dock |
| Desktop | a busy laptop desktop: browser pin, files window, notes list, sticky note, calendar widget and dock |
| iPhone | lock screen notifications |
| Locker | grey locker doors with draggable stickers and a label band |
| Handwritten | big handwriting over a photo or paper |
| Magazine | an editorial grid of colour blocks and photo crops |
| Label | a photo annotated with blue label boxes and huge thin type |
| Overlay | huge staggered lowercase type over a full photo, with a footnote |
| Dots | the title drawn as connect-the-dots lettering, with numbered stray dots |
| Dock | a dock generator: your title on a wallpaper with a big editable dock |
| Marker | a message bubble on textured paper with blue marker notes, an arrow, circled words and underlines in your handwriting font |
| Scrapbook | a starry collage with a spiral notebook and polaroid |

Everything is editable: the text, five colours plus presets for each style, fonts for titles, body and handwriting, text sizes, a photo, and 12 kinds of stickers you can drag, rotate, resize and recolour. The dock in the macOS and Desktop styles is editable too: add, remove and reorder icons, upload your own icon images or make simple ones with a label and two colours, pick from 23 generic app icons or quick sets (Everyday, Creative, Cozy, Minimal), change the bar colour and opacity, show or hide the trash, and download the dock on its own as a transparent PNG.

## How the recap works here

On GitHub Pages the page has no direct line to Claude, so recaps use copy and paste:

1. Write your entry and press **Turn into a zine**.
2. Press **Copy prompt**, open [claude.ai](https://claude.ai/new), paste the prompt and send it.
3. Copy Claude's whole reply, paste it back into the page and press **Use this reply**.

**Use a reference** works the same way. Attach your reference screenshot to the same message in Claude, and the page applies the closest style, colours and fonts.

If you'd rather skip the copying, you can also type the visual text yourself under **Edit visual**.

## Where things are saved

Entries, photos and added fonts are kept in your browser (localStorage) on the device you use. Nothing is sent to a server. Clearing your browser data removes them.

## Fonts

- **Pen Handwriting, Crayon Handwriting, Kids Handwriting** (in `fonts/`) are made from my own handwriting.
- Display and body fonts load from Google Fonts.
- Fonts with licenses that don't allow redistribution are **not** in this repo. Add them from your own computer with **Edit visual → Font → Add font**. They stay in your browser only.

## Run it locally

It's one HTML file with no build step:

```sh
npx serve .
# or
python3 -m http.server
```

Then open the address it prints. Opening `index.html` directly also works, but some browsers block local fonts that way.

## Built with

Plain HTML, CSS and JavaScript, plus [html2canvas](https://html2canvas.hertzen.com/) for the PNG export.
