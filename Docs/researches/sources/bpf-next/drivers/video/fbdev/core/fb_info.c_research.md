# Research: sources/bpf-next/drivers/video/fbdev/core/fb_info.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_info.c`
Purpose: allocation and release helpers for `struct fb_info`. Important symbols/config: `framebuffer_alloc()` reserves zeroed `fb_info` plus aligned private area in one allocation; `framebuffer_release()` destroys optional backlight mutex and frees only when refcount is zero. Dependencies/integration: almost every fbdev driver uses these entry points. Risks: alignment padding is hand-computed, and callers must manage the lifetime/refcount contract correctly before release. Study notes: this is small but central because it defines where driver-private `info->par` storage lives.
