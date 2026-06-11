# Research: sources/bpf-next/lib/fonts/font_10x18.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fonts/font_10x18.c`
- Purpose: embeds the 10x18 bitmap font and publishes its descriptor.
- Important symbols/config: `FONTDATAMAX 9216`, static `fontdata_10x18` containing the raw glyph table in `struct font_data`, and exported `const struct font_desc font_10x18` with `.idx = FONT10x18_IDX`, `.width = 10`, `.height = 18`, `.charcount = 256`, and SPARC-specific `.pref`.
- Dependencies/integration: depends on `font.h` for the blob layout and index constants; consumers will use the `font_desc` metadata plus the raw `data` pointer.
- Risks/study notes: this file is almost entirely immutable data, so review risk is data integrity rather than control flow; `FONTDATAMAX` must remain consistent with the glyph blob size, and any corruption would surface as rendering defects rather than obvious logic failures.
