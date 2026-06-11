# Research: sources/bpf-next/lib/fonts/font_8x16.c

Source group: `group-003971-2054f96dba63`
Grouped report: `Docs/researches/groups/group-003971-2054f96dba63_research.md`

## `sources/bpf-next/lib/fonts/font_8x16.c`
Purpose: defines a built-in 8x16 VGA bitmap font as static data plus a public `font_desc` descriptor. The file is generator-produced (`cpi2fnt`), so it is primarily a data asset, not handwritten logic.

Important symbols/configuration: `FONTDATAMAX` is `4096`, matching `256` glyphs × `16` rows per glyph × `1` byte per row. `fontdata_8x16` is a `struct font_data` whose payload is a flat row-major byte table. `font_vga_8x16` publishes metadata: `.idx = VGA8x16_IDX`, `.name = "VGA8x16"`, `.width = 8`, `.height = 16`, `.charcount = 256`, `.pref = 0`. `EXPORT_SYMBOL(font_vga_8x16)` makes the descriptor visible outside this translation unit.

Dependencies/integration role: depends on `font.h` for `struct font_data`, `struct font_desc`, and index constants, and on `<linux/module.h>` for `EXPORT_SYMBOL`. This is part of the kernel font registry surface: consumers can use the descriptor metadata and raw bitmap pointer to render text or select a default console font.

Risks: the table is huge and effectively opaque, so accidental byte edits are hard to review. There is no visible compile-time assertion that `FONTDATAMAX` matches the initializer length. Because this is generated data, manual modification is brittle and regeneration provenance matters.

Study notes: each glyph is 16 consecutive bytes; comments annotate glyph number, codepoint, printable label, and binary bit pattern. The first header tuple in `fontdata_8x16` appears to carry metadata for the font blob, but its field meanings are defined elsewhere in `font.h`.
