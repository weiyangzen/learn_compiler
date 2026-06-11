# Research: sources/bpf-next/drivers/video/fbdev/pxa168fb.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxa168fb.c`
- Purpose: Framebuffer driver for the Marvell PXA168/910 LCD controller, programming “dumb panel” timing/output registers and graphics DMA.
- Important symbols/config:
  - Pixel-format normalization is split between `determine_best_pix_fmt()`, `set_pix_fmt()`, and `fbi->pix_fmt`.
  - `pxa168fb_check_var()` validates geometry, total timing <= 2048, and framebuffer size.
  - `set_clock_divider()` converts fb `pixclock` into controller divider programming at `LCD_CFG_SCLK_DIV`.
  - `set_dma_control0()/1()`, `set_graphics_start()`, `set_dumb_panel_control()`, and `set_dumb_screen_dimensions()` are the main register writers.
  - `pxa168fb_probe()` allocates WC DMA framebuffer memory, maps registers, applies platform-provided mode/pixel format, enables clock/IRQ, and registers fbdev.
- Dependencies/integration:
  - Depends on platform data `struct pxa168fb_mach_info` from `<video/pxa168fb.h>` plus local register/macro header `pxa168fb.h`.
  - Uses platform resources, `LCDCLK`, WC DMA memory, shared IRQ, and modelist generation from platform modes.
  - Registers as a `platform_driver` named `"pxa168-fb"`.
- Risks:
  - `pxa168fb_check_var()` writes `fbi->pix_fmt` as a side effect during validation; callers assume this remains consistent with the later applied `var`.
  - `clk_prepare_enable(fbi->clk)` return value is ignored.
  - IRQ handler only clears `GRA_FRAME_IRQ0`; other interrupt causes are ignored.
  - `set_mode()` with `ystretch` can make `yres_virtual` fill all framebuffer memory, so panning size depends on allocated `smem_len`.
- Study notes:
  - Read `probe()` first to see lifetime and resource ownership.
  - The effective display programming path is `set_mode()`/`pxa168fb_init_mode()` -> `check_var()` -> `set_par()`.
  - Local header macros are essential; this `.c` is not readable in isolation.
