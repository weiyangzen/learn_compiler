# Research: sources/bpf-next/drivers/video/fbdev/core/sysimgblt.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/sysimgblt.c`
Thin exported wrapper for system-memory image blits: `sys_imageblit()` warns once if `FBINFO_VIRTFB` is missing, then unconditionally delegates to `fb_imageblit()`. The `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE` gate only affects included helper code via `FB_REV_PIXELS_IN_BYTE`; this file itself has no pixel logic. Integration role is a small fbdev helper module; main visible risk is that non-virtual framebuffers are only warned about, not rejected.
