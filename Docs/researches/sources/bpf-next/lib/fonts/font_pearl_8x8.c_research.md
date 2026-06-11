# Research: sources/bpf-next/lib/fonts/font_pearl_8x8.c

Source group: `group-003972-461d6cc62d65`
Grouped report: `Docs/researches/groups/group-003972-461d6cc62d65_research.md`

## `sources/bpf-next/lib/fonts/font_pearl_8x8.c`
- Purpose: defines a built-in 8x8 bitmap font named `PEARL8x8`; the file is data-only and marked as generated/combined legacy font content.
- Important symbols/configuration: `FONTDATAMAX` is `2048`, matching `256` glyphs at `8` rows x `1` byte per row. `fontdata_pearl8x8` is a `static const struct font_data` with an inline byte table for all glyphs. `font_pearl_8x8` is the exported `struct font_desc` with `.idx = PEARL8x8_IDX`, `.width = 8`, `.height = 8`, `.charcount = 256`, `.pref = 2`.
- Dependencies: only includes `"font.h"`, so layout and meaning of `struct font_data`, `struct font_desc`, and `PEARL8x8_IDX` come from that header.
- Integration role: supplies one of the kernel’s compiled-in console/framebuffer font descriptors. Consumers use `.data` plus width/height metadata rather than interpreting raw bytes ad hoc.
- Risks: the file has no logic or validation, so correctness depends entirely on the byte table and the metadata staying in sync. Any edit that changes glyph count, cell size, or ordering would silently corrupt rendering. Extended glyph coverage includes box-drawing and accented characters, so compatibility expectations are broader than plain ASCII.
- Study notes: each glyph is stored as 8 consecutive bytes, MSB-first per row by convention implied elsewhere in this subset. The character set appears CP437-like, which matters if tracing terminal/console rendering behavior.
