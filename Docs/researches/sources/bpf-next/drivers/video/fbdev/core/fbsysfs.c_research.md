# Research: sources/bpf-next/drivers/video/fbdev/core/fbsysfs.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbsysfs.c`
- Purpose: sysfs attribute implementation for framebuffer devices (`fb%d`) and their mutable mode/state controls.
- Important symbols: `activate()` wraps `fb_set_var()` + `fbcon_update_vcs()`. Attributes include `mode`, `modes`, `bits_per_pixel`, `rotate`, `virtual_size`, `pan`, `blank`, `state`, `stride`, `name`; device creation/destruction is via `fb_device_create()` / `fb_device_destroy()`.
- Dependencies/integration: uses `fb_info->modelist`, `fb_new_modelist()`, `fb_blank()`, `fb_pan_display()`, `fb_set_suspend()`, and fbcon synchronization via `console_lock()` plus `fbcon_fb_blanked()` / `fbcon_update_vcs()`.
- Concurrency notes: mutable operations generally take `console_lock`, and some also `lock_fb_info()`. `activate()` explicitly forces modesets with `FB_ACTIVATE_FORCE`.
- Risks: `store_modes()` replaces the whole modelist from raw binary input; `store_console()` / `store_cursor()` and corresponding show functions are stubbed out, so those sysfs files are placeholders. Comments in `fbcon.c` mention `fbsysfs.c` historically missing proper fb locking, so this file is part of the locking-sensitive surface.
- Study notes: useful for understanding the user-facing management plane of fbdev beyond ioctls.
