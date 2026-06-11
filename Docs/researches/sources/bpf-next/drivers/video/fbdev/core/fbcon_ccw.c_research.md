# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon_ccw.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_ccw.c`
- Purpose: `fbcon_bitops` backend for 270-degree software rotation (`FB_ROTATE_CCW`).
- Important symbols: `ccw_bmove`, `ccw_clear`, `ccw_putcs`, `ccw_clear_margins`, `ccw_cursor`, `ccw_update_start`; exported selector `fbcon_set_bitops_ccw()`.
- Dependencies/integration: depends on `par->rotated.buf` prepared by `fbcon_rotate_font()`, framebuffer pixmap helpers (`fb_get_buffer_offset`, `fb_pad_aligned_buffer`), fbops draw callbacks (`fb_copyarea`, `fb_fillrect`, `fb_imageblit`, optional `fb_cursor`), and `soft_cursor()` fallback.
- Rotation math: remaps text-space `(x,y)` to framebuffer coordinates using `GETVYRES()` and swaps glyph dimensions (`image.width = font.height`, `image.height = font.width * cnt`); cursor mask is built unrotated then rotated with `font_glyph_rotate_270()`.
- Risks: dynamic allocations in cursor/attribute paths use `GFP_ATOMIC`/`GFP_KERNEL`; failure just drops updates. Attribute handling is monochrome-only via `get_attribute()`, so bugs there affect underline/bold/reverse rendering. Correctness depends on `par->rotated.buf` being up to date.
- Study notes: compare with `fbcon_cw.c` and `fbcon_ud.c`; only the coordinate transforms and glyph packing differ materially.
