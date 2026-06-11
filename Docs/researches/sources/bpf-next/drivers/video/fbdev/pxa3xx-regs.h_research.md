# Research: sources/bpf-next/drivers/video/fbdev/pxa3xx-regs.h

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-regs.h`
- Purpose: Register and bitfield definitions for the PXA LCD controller family, used heavily by `pxafb.c`.
- Important symbols/config:
  - Core control/status registers: `LCCR0..5`, `LCSR`, `LCSR1`, `LIIDR`, frame-branch registers, overlay registers, smart-panel registers.
  - Helper macros for packing timing fields: `LCCR1_*`, `LCCR2_*`, `LCCR3_*`, overlay control macros, palette command bit `LDCMD_PAL`.
  - Status/mask bits for IRQ handling and frame-branch completion.
- Dependencies/integration:
  - This header is the hardware contract behind `pxafb.c` timing setup, palette DMA chaining, smart-panel commands, and overlay control.
- Risks:
  - Packed-field macros assume callers pass already-valid values; many are “minus 1” encodings.
  - Overlay and smart-panel paths share the same register namespace, so mode-specific misuse is easy.
- Study notes:
  - Best read alongside `setup_parallel_timing()`, `setup_frame_dma()`, and overlay enable/disable routines in `pxafb.c`.
  - Distinguish control bits from status bits; names are similar but roles differ.
