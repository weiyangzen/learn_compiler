# Research: sources/bpf-next/lib/fonts/font_acorn_8x8.c

Source group: `group-003971-2054f96dba63`
Grouped report: `Docs/researches/groups/group-003971-2054f96dba63_research.md`

## `sources/bpf-next/lib/fonts/font_acorn_8x8.c`
Purpose: defines an alternate 8x8 “Acorn-like” font with PC graphics characters. Unlike the VGA files, this looks custom-curated rather than machine-generated.

Important symbols/configuration: `FONTDATAMAX` is `2048`, again matching `256 × 8`. The glyph blob is `acorndata_8x8`; the descriptor is `font_acorn_8x8` with `.idx = ACORN8x8_IDX`, `.name = "Acorn8x8"`, `.width = 8`, `.height = 8`, `.charcount = 256`. Preference is conditional: `.pref = 20` under `CONFIG_ARCH_ACORN`, otherwise `0`. That is the only visible build-time selection logic in this set of files.

Dependencies/integration role: depends on `font.h` and on the preprocessor symbol `CONFIG_ARCH_ACORN`. It provides an architecture-preferred font option for Acorn builds while still remaining available as a generic font descriptor elsewhere.

Risks: many control/extended slots are obvious placeholders (`0x3c` repeated patterns or similar filler), so coverage quality is uneven across the full 256-character range. Because the table is handwritten-looking and sparse in rationale, regressions in specific glyphs would be easy to miss.

Study notes: this file is a good contrast with the VGA fonts. It shows that the font subsystem accepts arbitrary 256-glyph row-major bitmaps as long as `font_desc` metadata matches. The `CONFIG_ARCH_ACORN` preference toggle is the main integration clue.
