# OK — a two-letter ledger

An interactive new-media narrative in six entries (New Media Writing Prize 2026–27 entry).

**Read it:** https://wlsdnn1212-eng.github.io/ok-ledger/ — or https://htmlpreview.github.io/?https://raw.githubusercontent.com/wlsdnn1212-eng/ok-ledger/main/index.html

## What it is

Six short scenes, each built around the moment somebody says **OK**. The reader keeps a ledger: for each scene they decide what the two letters meant — the face value, a kindness spent to spare the other, a door closing politely, or their own reflection. After the sixth entry the ledger totals the readings, names the kind of reader you are (A Literalist of OK / A Reader of Kindness / A Keeper of Doors / A Mirror), and asks for the word *you* say when you don't mean yes. That word is printed into the closing line and encoded, with your six readings, into the page's link, so a ledger can be handed on to someone else (`#213213.word`).

## New media elements

- Choice-based, branching narrative with immediate after-text for every path (18 after-texts in all).
- Word-swapping: the OK in each sentence can be replaced with the same word in another mouth (오케이, d'accord, はい, 好的, 응, 네 …) — translation as interaction.
- Computed reading: counts of four reading-kinds produce one of four archetypes and an assembled assessment.
- Reader-authored text: a word typed by the reader is written into the ending and into the shareable URL.
- Shareable state: the whole ledger travels inside the URL fragment (no server, no storage).
- Synthesised sound: an opt-in stamp thud and paper noise generated with the Web Audio API — no audio files.
- Single self-contained HTML page: no external libraries, fonts, trackers or network requests. Keyboard operable (1–3 to choose), screen-reader live region, `prefers-reduced-motion` respected, mobile-first layout.

## Files

- `index.html` — the work (single file, self-contained).
- `plaintext.md` — a plain-text edition of the six entries and their readings.

## Author note

Written and designed by Jinwoo Ok (Seoul, 2026). An AI writing assistant (Claude) was used as a co-creative platform: concept, structure, design, code and final text were directed and revised by the author and developed together with the assistant. The stamp sound is synthesised in the browser.
