# Research: sources/bpf-next/drivers/video/fbdev/core/fb_draw.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_draw.h`
Purpose: shared primitive operations for generic raster engines: bit/byte reversal, address movement, masked word updates, palette lookup, and endian-aware shift helpers. Important symbols/config: `fb_address_forward/backward()`, `fb_modify_offset()`, `fb_palette()`, `fb_left()/fb_right()`, `struct fb_reverse`, `fb_reverse_long()`, `fb_pixel_mask()`, `fb_reverse_init()`. Dependencies/integration: included by `fb_copyarea.h`, `fb_fillrect.h`, and `fb_imageblit.h`; depends on `fb_be_math(info)` and optional reverse-pixel-in-byte support. Risks: these helpers encode the fundamental interpretation of “screen-left/screen-right” under mixed endian/pixel orders, so small bugs propagate everywhere. Study notes: understanding `fb_reverse_init()` is essential before reading any of the generic draw engines.
