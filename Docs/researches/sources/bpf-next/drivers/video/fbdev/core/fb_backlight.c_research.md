# Research: sources/bpf-next/drivers/video/fbdev/core/fb_backlight.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_backlight.c`
Purpose: optional fbdev-backlight glue providing a default brightness curve and blank-state notifications. Important symbols/config: compiled only when `CONFIG_FB_BACKLIGHT` is enabled; key APIs are `fb_bl_default_curve()`, `fb_bl_device()`, and `fb_bl_notify_blank()`. Dependencies/integration: uses backlight core and `fb_info`’s `bl_curve`, `bl_dev`, and mutex; meant for fb drivers exposing backlight devices. Risks: almost no policy besides linear curve generation, but notification behavior differs depending on whether `info->bl_dev` is set or it must notify all backlights. Study notes: the code is intentionally tiny; the real contract is in `struct fb_info`.
