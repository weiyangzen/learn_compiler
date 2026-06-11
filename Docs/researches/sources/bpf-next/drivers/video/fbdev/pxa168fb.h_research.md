# Research: sources/bpf-next/drivers/video/fbdev/pxa168fb.h

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxa168fb.h`
- Purpose: Register map and bitfield macros for the PXA168 LCD/SPU block used by `pxa168fb.c`.
- Important symbols/config:
  - Address offsets for DMA/video/graphics start, pitch, active area, porch, blanking, SRAM, clock divider, dumb-panel control, pad control, and IRQ registers.
  - Bitfield helpers such as `CFG_GRA_ENA()`, `CFG_GRAFORMAT()`, `CFG_INV_*()`, `GRA_FRAME_IRQ0_ENA()`.
  - Enumerated hardware pixel/panel modes: `VMODE_*`, `GMODE_*`, `DUMB*`, `IOPAD_*`.
- Dependencies/integration:
  - Consumed directly by `pxa168fb.c`; provides ABI-like hardware constants rather than kernel/user ABI.
  - Many macros mirror exact register layout, so they are part of the hardware programming contract.
- Risks:
  - Macro volume is high; wrong macro selection can silently misprogram unrelated bits.
  - Some names overlap conceptually (`DMAFORMAT` vs `GRAFORMAT`, `VMODE_*` vs `GMODE_*`), so call-site discipline matters.
- Study notes:
  - Group by register families: graphics DMA, timing/porch, dumb-panel control, IRQs.
  - When reading the driver, map each `writel()` target back here to understand field semantics.
