# Research: sources/bpf-next/lib/fonts/font_6x8.c

Source group: `group-003970-9e9fd68597f7`
Grouped report: `Docs/researches/groups/group-003970-9e9fd68597f7_research.md`

## `sources/bpf-next/lib/fonts/font_6x8.c`
Purpose: defines a compact 6x8 bitmap font and exports it as `font_6x8`.

Important symbols/configuration:
- `FONTDATAMAX 2048` equals `256 * 8`.
- `static const struct font_data fontdata_6x8` stores 8 bytes per glyph.
- `const struct font_desc font_6x8` sets `FONT6x8_IDX`, name `"6x8"`, `width = 6`, `height = 8`, `charcount = 256`, `pref = 0`.
- Bitmap comments show only 6 visible columns even though each row is stored in one byte.

Dependencies:
- Includes `"font.h"` only.
- Depends on `struct font_data`, `struct font_desc`, and `FONT6x8_IDX`.

Integration role:
- Likely the smallest built-in font option in this subset, intended for consumers that want dense text rendering.
- Exposes only the descriptor symbol; raw glyph storage remains internal to the TU.

Risks:
- As with the other files, correctness is entirely data-driven; a one-byte shift corrupts a glyph with no compile-time detection.
- `FONTDATAMAX` is hard-coded rather than expressed from `height` and `charcount`.
- Because width is narrower than storage, unused bits can hide accidental formatting or conversion errors.

Study notes:
- This file mirrors the same structural template as `font_6x10.c`, which suggests these assets are meant to be interchangeable through `font_desc`.
- Extended-range glyphs include accented letters and line-drawing characters, so the font is not ASCII-only.
