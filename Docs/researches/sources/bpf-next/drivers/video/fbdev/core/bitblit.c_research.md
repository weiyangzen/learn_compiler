# Research: sources/bpf-next/drivers/video/fbdev/core/bitblit.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/bitblit.c`
Purpose: fbcon bitblit backend implementing accelerated console text operations on top of fbdev `fb_copyarea`, `fb_fillrect`, `fb_imageblit`, and optional hardware cursor. Important symbols/config: `update_attr()`, `bit_bmove()`, `bit_clear()`, `bit_putcs_*()`, `bit_cursor()`, `bit_update_start()`, and exported setup hook `fbcon_set_bitops_ur()`. Dependencies/integration: sits between virtual console state (`struct vc_data`, fonts, attributes) and driver fbops; uses pixmap scratch buffers and can fall back to `soft_cursor()`. Risks: alignment-sensitive glyph packing, dynamic allocations in atomic-ish console paths, and attribute transforms must match font geometry precisely. Study notes: to understand fbcon performance, follow how batches of glyphs are packed into a temporary 1bpp image and handed to `fb_imageblit`.
