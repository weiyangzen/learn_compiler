# Research: sources/bpf-next/drivers/video/fbdev/omap/lcdc.h

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcdc.h`
Purpose: OMAP1 LCDC register definitions and internal controller exports.

Important symbols/configuration: MMIO addresses for LCDC control/timing/status registers; status/IRQ/control bit macros; declarations for DMA callback registration and `omap1_int_ctrl`.

Dependencies/integration role: used by `lcdc.c`, `lcd_dma.c`, and `sossi.c`.

Risks: raw constants bind the implementation to OMAP1 register layout; no namespacing beyond this driver family.

Study notes: status/IRQ bit definitions are directly reflected in `lcdc_irq_handler()` reset/completion logic.
