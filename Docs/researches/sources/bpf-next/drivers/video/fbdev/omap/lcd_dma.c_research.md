# Research: sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.c`
Purpose: low-level OMAP1 LCD DMA support shared by the internal LCD controller and external controller paths. It programs LCD DMA descriptors/registers, supports OMAP1510 and OMAP1610 variants, and exposes exported helper APIs.

Important symbols/configuration: global `lcd_dma` state tracks reservation, callback, geometry, rotation/mirror/scaling, and controller mode; `omap_set_lcd_dma_b1*()` setters populate state; `set_b1_regs()` translates logical framebuffer layout into top/bottom addresses plus element/frame increments; `omap_request_lcd_dma()`, `omap_setup_lcd_dma()`, `omap_enable_lcd_dma()`, and `omap_stop_lcd_dma()` are the main lifecycle; `lcd_dma_irq_handler()` delivers block completion on OMAP16xx.

Dependencies/integration role: depends on `lcd_dma.h` register definitions, `lcdc.h`, OMAP SoC helpers/macros (`cpu_is_omap15xx/16xx`), and IRQ `INT_DMA_LCD`. `lcdc.c` is the main consumer; `sossi.c` uses the exported enable/stop APIs.

Risks: many unsupported combinations trigger `BUG()` instead of graceful failure; state is singleton and minimally locked; register programming is architecture-specific and assumes precise address semantics, including the OMAP1510 `bottom += 2` quirk for 32-bit transfers.

Study notes: `PIXADDR`/`PIXSTEP` inside `set_b1_regs()` are the core of rotation/mirror logic; understanding those formulas is key to the transform model.
