# Research: sources/bpf-next/drivers/video/fbdev/core/fbcmap.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcmap.c`
Purpose: core colormap allocation, copying, default palette generation, user import/export, and driver programming glue. Important symbols/config: static default 2/4/8/16-color maps, `fb_alloc_cmap[_gfp]()`, `fb_dealloc_cmap()`, `fb_copy_cmap()`, `fb_cmap_to_user()`, `fb_set_cmap()`, `fb_set_user_cmap()`, `fb_default_cmap()`, `fb_invert_cmaps()`. Dependencies/integration: used by both drivers and `/dev/fb` ioctl handling; updates `info->cmap` after successful hardware programming via `fb_setcolreg` or driver `fb_setcmap`. Risks: cmap length/start offset math is manual, transparency is optional and asymmetrical, and defaults only go up to 16 entries even though callers may allocate larger cmaps. Study notes: this file is the canonical palette-management layer between userspace ioctls and driver register programming.
