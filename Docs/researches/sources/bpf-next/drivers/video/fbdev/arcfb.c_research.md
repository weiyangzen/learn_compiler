# Research: sources/bpf-next/drivers/video/fbdev/arcfb.c

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/arcfb.c`
Purpose: framebuffer driver for the Arc monochrome LCD board built from KS108 controller tiles. It maintains a flat shadow framebuffer in RAM and pushes changed regions to a tiled/paged GPIO-driven LCD.

Important symbols/configuration:
- Module parameters define nearly the whole hardware contract: `num_cols`, `num_rows`, `dio_addr`, `cio_addr`, `c2io_addr`, `tuhold`, `splashval`, `nosplash`, `arcfb_enable`, `irq`.
- `struct arcfb_par` stores IO addresses, chip-select lookup table `cslut`, optional IRQ, refcount, spinlock, and back-pointer to `fb_info`.
- Low-level KS108 helpers: `ks108_writeb_ctl`, `ks108_writeb_data`, `ks108_set_start_line`, `ks108_set_yaddr`, `ks108_set_xaddr`, `ks108_clear_lcd`.
- Update pipeline is hierarchical: `arcfb_damage_range/area` -> `arcfb_lcd_update()` -> `_horiz()` -> `_vert()` -> `_page()`, converting shadow-buffer rectangles into 64x64 tile and 8-line page writes.
- Deferred sysmem helpers are used through `FB_GEN_DEFAULT_DEFERRED_SYSMEM_OPS` and `__FB_DEFAULT_DEFERRED_OPS_*`.

Dependencies:
- Depends on generic fb deferred-I/O/sysmem helper macros from fbdev core.
- Uses raw port I/O (`inb/outb`) and optional IRQ signaling from the Arc board.
- Exposes extra ioctls from `<linux/arcfb.h>` such as `FBIO_WAITEVENT` and `FBIO_GETCONTROL2`.

Integration role:
- `arcfb_init()` only activates when `arcfb_enable` is set, then self-registers both a platform driver and a synthetic platform device named `"arcfb"`.
- The driver is intentionally non-autoprobed; users must provide geometry and IO resources manually.

Risks:
- Hardware discovery is effectively absent; missing or wrong IO parameters only fail late.
- `par->cslut` is initialized only for two entries in visible code, so larger `num_cols*num_rows` configurations appear underdefined here.
- The LCD update code assumes tight geometric properties and bit packing; off-by-one or geometry mismatches would manifest as corrupted tile updates rather than clean failures.
- Waitqueue/IRQ path is optional; `FBIO_WAITEVENT` is invalid without IRQ support.

Study notes:
- Treat this as a shadow-buffer plus flush engine, not a memory-mapped framebuffer.
- The most important logic to inspect is the rectangle decomposition in `arcfb_lcd_update_*`, because that is where flat fb coordinates are converted to KS108 page writes.
