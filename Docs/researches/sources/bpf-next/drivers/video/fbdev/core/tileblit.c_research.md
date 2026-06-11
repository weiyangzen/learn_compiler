# Research: sources/bpf-next/drivers/video/fbdev/core/tileblit.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/tileblit.c`
Implements the `fbcon_bitops` bridge for tile-oriented framebuffer drivers: move, clear, putcs, margin clearing, cursor, and pan/update start. Important symbols are `tile_fbcon_bitops`, `fbcon_set_tileops()`, and the `info->tileops->fb_tile*` callback family; `tile_putcs()` uses `fb_get_buffer_offset()` scratch space and converts console glyph indices into a `u32` array. Integration role is console-to-tile glue; the main visible assumption/risk is that `info->tileops` and `info->fbcon_par` are valid, because there are no local null checks.
