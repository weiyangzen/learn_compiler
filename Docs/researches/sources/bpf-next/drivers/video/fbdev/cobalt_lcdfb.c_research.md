# Research: sources/bpf-next/drivers/video/fbdev/cobalt_lcdfb.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/cobalt_lcdfb.c`
Purpose: very small fbdev driver exposing a 16x2 character LCD as a text framebuffer on Cobalt/SEAD3 hardware. Important symbols/config: LCD command constants, `lcd_busy_wait()`, `lcd_clear()`, custom `fb_read`/`fb_write` implementations that translate file offsets to LCD DDRAM positions, and `fb_cursor` support via `cobalt_lcdfb_cursor()`. Dependencies/integration: platform resource mapping plus minimal fbdev registration; no pixel drawing path, just text-mode semantics through direct command/data MMIO. Risks: polling timeouts are short and sleep-interruptible, geometry is fixed (`LCD_XRES_MAX`, `LCD_YRES_MAX`), file offsets have custom wrap behavior at `0x0f -> 0x40`, and user I/O is serialized only by higher layers. Study notes: this is better read as a char-LCD command adapter using fbdev ABI, not a conventional raster framebuffer.
