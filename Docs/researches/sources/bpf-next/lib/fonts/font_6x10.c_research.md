# Research: sources/bpf-next/lib/fonts/font_6x10.c

Source group: `group-003970-9e9fd68597f7`
Grouped report: `Docs/researches/groups/group-003970-9e9fd68597f7_research.md`

## `sources/bpf-next/lib/fonts/font_6x10.c`
Purpose: defines a built-in 6x10 bitmap font as static read-only glyph data plus one exported descriptor, `font_6x10`.

Important symbols/configuration:
- `FONTDATAMAX 2560` matches `256 glyphs * 10 rows`.
- `static const struct font_data fontdata_6x10` stores the raw byte-per-row bitmap table.
- `const struct font_desc font_6x10` exports metadata: `FONT6x10_IDX`, name `"6x10"`, `width = 6`, `height = 10`, `charcount = 256`, `pref = 0`.
- Each glyph is encoded as 10 bytes; visible comments document codepoint and bit pattern.

Dependencies:
- Only includes `"font.h"`.
- Relies on `struct font_data`, `struct font_desc`, and `FONT6x10_IDX` from that header.

Integration role:
- This is data-only infrastructure for whatever font registry/selection code consumes `font_desc`.
- The public integration point is the global `font_6x10` symbol; the large bitmap table stays file-local except through `.data = fontdata_6x10.data`.

Risks:
- No generation metadata; this looks hand-maintained or imported data, so accidental single-byte edits are hard to review.
- Width is 6 but storage is byte-aligned; upper bits are unused/padding, so bit-order mistakes are easy when editing.
- `FONTDATAMAX` is manually duplicated instead of derived from `height * charcount`.

Study notes:
- Coverage is full 8-bit range, not just printable ASCII; many low and high codepoints are control-picture or box/legacy glyphs.
- There is no rendering logic here, only bitmap assets and descriptor wiring.
