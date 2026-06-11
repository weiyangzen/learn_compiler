# Research: sources/bpf-next/include/linux/fb.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fb.h`
- Purpose: primary internal fbdev API header, defining framebuffer state, ops, helpers, deferred I/O, tileblitting, mode handling, EDID/modelist helpers, and registration interfaces.
- Important symbols: `struct fb_info` is the core device object; `struct fb_ops` is the driver callback vtable; helper ops macros such as `FB_DEFAULT_IOMEM_OPS`, deferred-I/O generator macros, accel/state flags (`FBINFO_*`), and mode/color-map structures (`fb_monspecs`, `fb_videomode`, `fb_pixmap`).
- Dependencies/integration: sits between UAPI `<uapi/linux/fb.h>`, fbcon, console, backlight/LCD, deferred I/O, mode database, and architecture video headers. Many declarations are only meaningful when companion configs are enabled.
- Risks/study notes: this header mixes ABI-facing structures, driver contracts, and convenience macros, so it is a high-coupling interface. There is a visible macro bug: `fb_notice(info, ...)` formats `(fb_info)->node` instead of `(info)->node`, unlike neighboring macros. Deferred-I/O generator macros are also important because they silently wrap drawing/write paths with damage tracking.
