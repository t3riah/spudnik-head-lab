# Spudnik — Head Lab

Build a potato-headed space traveller in the browser. Pick a head shape, skin, texture, eyes, brows, nose, mouth, ears, top, antenna, hat, eyewear, markings and gadgets, then dress the sky around it with real planets, moons, stars, comets, nebulae, galaxies and spacecraft.

Live at https://spudnik.no13thfloor.org

Single static file, no build step, no accounts, no tracking. Your head is saved in your browser (localStorage) and can be exported and imported as JSON from the Export / import button.

## What it does

- 15 editor tabs: Moods, Head, Eyes, Brows, Nose, Mouth, Ears, Top, Antenna, Hats, Eyewear, Markings, Gadgets, Sky, Cosmos
- 8 head shapes, 5 procedural skin textures, 10 moods, 15 eye styles
- 100+ cosmos objects across 12 categories, draggable on the stage, with names toggle
- Undo / redo (Ctrl+Z / Ctrl+Shift+Z), Random head, Random everything, fine-tune placement sliders
- View modes: Wide, Full, Face, Auto (zooms to the part being edited)
- Export / import as `spudnik-head` JSON, version 1

## Testing

Tested Dec 1, 2026 before publishing: JS syntax checked, all 15 tabs exercised at 390px phone width and 1280px desktop, all 8 head shapes, all 10 moods, all 12 cosmos categories, random / undo / redo, export / import round-trip, persistence across reload, and hostile imports (garbage JSON, missing fields, unknown head shape / texture / slot / cosmos object, bad colours, huge numbers, corrupted localStorage). Zero page errors. Hostile or corrupted saved data is now sanitised back to a working head instead of blanking the page. Mobile pass Dec 1, 2026: no horizontal overflow at 320, 360, 390 and 428px or in landscape; header buttons, view-mode pill, colour swatches, pills and panel buttons are 44px tall; sliders have 28px thumbs; pull-to-refresh and double-tap zoom no longer fight the cosmos drag; taps on options and tabs verified by touchscreen. Dec 1, 2026 update: a prominent Random everything button and a Reset button now sit in every panel header next to Surprise me (Reset restores the default head and sky, and Undo brings back what you had); the tab rail has arrow buttons at both ends plus a fade on the trailing edge so it is clear more tabs hide past Mouth. Resize, Dec 1, 2026: size can be changed four ways, the Size slider, Smaller / Bigger step buttons beside it, two-finger pinch right on the stage (planets, moons and spacecraft, and face parts too), and the scroll wheel over anything on the stage. Pinch and wheel are one Undo step each. Tap-to-activate, Dec 1, 2026: tap any planet, moon or spacecraft and it is selected (dashed ring stays on it) and the Cosmos panel jumps to it. Pinch is more sensitive now (a 1.8x finger spread gives about 2.4x size) and works even when the pinch starts on empty sky, resizing the selected item. The selected-object bar that used to sit at the top of the panel was removed Dec 1, 2026 as too obtrusive; Remove and the Smaller / Bigger buttons live in the selected object's details below the grid, as before. Panel header is now one clean segmented row: Surprise me, Random all, Reset. Cosmos panel rework, Dec 1, 2026: the 12 category pills are now one horizontal scroll strip with a trailing fade instead of a six-row cloud, same for the On your sky object list, and the active pill scrolls into view when picked. The details below the grid no longer repeat the Smaller / Bigger buttons or Remove, the bar at the top owns those now; Clear sky stays. Panel scrolling, Dec 1, 2026: tapping a category glides the panel back to the top so the new grid starts right below the header instead of staying scrolled down, the panel has iOS momentum scrolling and a compositor hint, and on phones in portrait the panel gets more of the screen (stage 10fr to 9fr, panel 11fr to 12fr) so about three grid rows show at once.
