# Research: sources/bpf-next/lib/fonts/font_7x14.c

Source group: `group-003970-9e9fd68597f7`
Grouped report: `Docs/researches/groups/group-003970-9e9fd68597f7_research.md`

## `sources/bpf-next/lib/fonts/font_7x14.c`
Purpose: defines a taller 7x14 bitmap font with a broad extended glyph set and exports it as `font_7x14`.

Important symbols/configuration:
- Banner says it was adapted from `font_8x16.c` by Jurriaan Kalkman in 05-2005.
- `FONTDATAMAX 3584` equals `256 * 14`.
- `static const struct font_data fontdata_7x14` stores 14 bytes per glyph.
- `const struct font_desc font_7x14` uses `FONT7x14_IDX`, name `"7x14"`, `width = 7`, `height = 14`, `charcount = 256`, `pref = 0`.
- Extended comments annotate many high-byte glyphs with semantic names (`Ç`, box-drawing, `Ω`, `±`, etc.), making this file easier to map to legacy encodings.

Dependencies:
- Includes `"font.h"`.
- Uses `struct font_data`, `struct font_desc`, and `FONT7x14_IDX`.

Integration role:
- Provides a larger readable raster font option while preserving the same descriptor-based interface as the 6-pixel-wide fonts.
- The exported symbol is the only visible hook; the huge bitmap stays in file-local static storage.

Risks:
- Adaptation from `8x16` implies historical transformation; any later edits need care because source-of-truth may live elsewhere.
- Width 7 still uses byte rows, so one padding bit exists per row and can be mishandled.
- This file has the richest non-ASCII set in the subset, so encoding assumptions are especially fragile if consumers expect Unicode rather than legacy 8-bit codepages.

Study notes:
- The high-half table visibly mixes accented Latin, currency, math, Greek, block, and box-drawing glyphs, which is typical of CP437-style console fonts.
- This file is the clearest example that these font sources are binary-asset definitions embedded directly in C, not algorithmic font renderers.
