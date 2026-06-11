# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.c`
- Purpose: maintains the rotated glyph cache used by software rotation backends.
- Important symbols: `fbcon_rotate_font()` checks whether source font or rotation changed, optionally syncs the device via `fbops->fb_sync`, then calls `font_data_rotate()` and updates `par->rotated.{fontdata,buf,bufsize,buf_rotate}`.
- Dependencies/integration: called through `bitops->rotate_font` from `fbcon_init()` and `fbcon_switch()`; relies on `font_data_rotate()` and `par->p->fontdata`.
- Risks: on rotation failure it frees the previous buffer and clears the cache, so callers need to handle fallback; this is why `fbcon.c` resets rotation to `FB_ROTATE_UR` if `rotate_font()` fails.
- Study notes: small file, but it is the pivot between font ownership in core fbcon and pixel layout in rotated renderers.
