# Research: sources/bpf-next/drivers/video/fbdev/atmel_lcdfb.c

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atmel_lcdfb.c`
- Purpose: fbdev driver for Atmel/AT91 LCDC, covering DT parsing, framebuffer memory management, mode programming, backlight/contrast, power control, and PM.
- Key symbols: `struct atmel_lcdfb_info` is the driver state; `atmel_lcdfb_check_var()` validates/clamps modes; `atmel_lcdfb_set_par()` programs clocks, timing, DMA, and format registers; `atmel_lcdfb_of_init()` builds pdata/modelist from DT; `atmel_lcdfb_interrupt()` handles FIFO underflow by scheduling `atmel_lcdfb_task()`.
- Dependencies/integration: relies on clocks, regulators, GPIO descriptors, DT `display` phandle and videomode helpers, plus register definitions from `video/atmel_lcdc.h`; bound as platform driver `atmel_lcdfb`.
- Risks: manual resource lifetime is long and error-prone, several stop/start paths poll registers with `msleep(10)`, the `spinlock_t` is mostly unused here, and underflow recovery is a full reset rather than targeted repair.
- Study notes: follow `probe -> of_init -> check_var -> alloc/map video memory -> set_par -> register_framebuffer`; `compute_hozval()` and color-field setup show SoC-generation quirks.
