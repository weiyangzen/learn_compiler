# Research: sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.h

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.h`
Purpose: register and API header for OMAP1 LCD DMA support.

Important symbols/configuration: base addresses and per-register offsets for OMAP1510 and OMAP1610 LCD DMA blocks; block-number enum; exported function declarations for reservation, setup, controller mode, and geometry/transform setters.

Dependencies/integration role: consumed by `lcd_dma.c`, `lcdc.c`, and `sossi.c`. It is hardware-facing ABI within this driver subset.

Risks: raw physical register constants make this tightly coupled to OMAP1 MMIO layout; no abstraction for newer SoCs.

Study notes: pair this with `set_b1_regs()` in `lcd_dma.c` and `setup_lcd_dma()` in `lcdc.c` to see how the header-level API maps to actual register writes.
