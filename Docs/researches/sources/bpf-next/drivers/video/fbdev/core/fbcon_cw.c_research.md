# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon_cw.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_cw.c`
- Purpose: `fbcon_bitops` backend for 90-degree software rotation (`FB_ROTATE_CW`).
- Important symbols: `cw_bmove`, `cw_clear`, `cw_putcs`, `cw_clear_margins`, `cw_cursor`, `cw_update_start`; exported selector `fbcon_set_bitops_cw()`.
- Dependencies/integration: same integration pattern as CCW backend: rotated font cache, pixmap buffer helpers, fbops drawing primitives, and software cursor fallback.
- Rotation math: maps text rows to decreasing X (`vxres - (...)`) and columns to increasing Y; `cw_putcs()` streams glyphs forward through the string, unlike CCW/UD reverse traversal; cursor mask uses `font_glyph_rotate_90()`.
- Risks: alignment/pixmap calculations (`scan_align`, `buf_align`, `maxcnt`) are performance-critical and easy to break for uncommon font geometries; cursor state is mutable and reused across redraws.
- Study notes: good file to read first among rotation backends because its control flow is straightforward and mirrors the common backend shape.
