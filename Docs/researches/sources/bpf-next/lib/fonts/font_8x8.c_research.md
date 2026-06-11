# Research: sources/bpf-next/lib/fonts/font_8x8.c

Source group: `group-003971-2054f96dba63`
Grouped report: `Docs/researches/groups/group-003971-2054f96dba63_research.md`

## `sources/bpf-next/lib/fonts/font_8x8.c`
Purpose: defines a built-in 8x8 VGA bitmap font, again as generated static data plus a `font_desc`. It is the compact counterpart to the 8x16 variant.

Important symbols/configuration: `FONTDATAMAX` is `2048`, matching `256 × 8`. `fontdata_8x8` stores the glyph rows as a flat byte array. `font_vga_8x8` sets `.idx = VGA8x8_IDX`, `.name = "VGA8x8"`, `.width = 8`, `.height = 8`, `.charcount = 256`, `.data = fontdata_8x8.data`, `.pref = 0`.

Dependencies/integration role: depends only on `font.h` in the visible file. It fills the same role as other font definition units: providing a statically linked descriptor plus glyph bytes for code that enumerates or selects fonts.

Risks: same data-maintenance risk as `font_8x16.c`; correctness is almost entirely in the table contents. In this visible file there is no `EXPORT_SYMBOL`, so external visibility depends on how the object is linked or referenced elsewhere; that distinction matters if code expects symbol export symmetry across fonts.

Study notes: encoding/layout mirrors the 8x16 font, just with 8 rows per glyph. Because it is also `cpi2fnt`-generated, the comments are useful for validating individual glyphs but not meant as editable source of truth.
