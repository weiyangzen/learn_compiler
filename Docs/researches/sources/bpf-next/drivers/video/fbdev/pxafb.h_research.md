# Research: sources/bpf-next/drivers/video/fbdev/pxafb.h

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxafb.h`
- Purpose: Internal data structures and constants for `pxafb.c`.
- Important symbols/config:
  - DMA/palette enums: `PAL_*`, `DMA_*`.
  - `struct pxafb_dma_descriptor` and `struct pxafb_dma_buff` define the in-memory descriptor/palette/cmd layout.
  - Overlay encoding helpers: `NONSTD_TO_XPOS`, `NONSTD_TO_YPOS`, `NONSTD_TO_PFOR`; overlay structs and ops.
  - `struct pxafb_info` aggregates fbdev state, DMA resources, register shadows, power hooks, optional smart-panel/overlay/cpufreq pieces.
  - Controller state enum `C_*`, basic resolution limits, `PXA_NAME`.
- Dependencies/integration:
  - Private header for `pxafb.c`; it is the structural map for nearly all runtime state.
  - Encodes internal conventions such as doubled DMA/palette descriptors for branch updates.
- Risks:
  - `struct pxafb_info` is dense and configuration-sensitive; field meaning changes with `#ifdef` blocks.
  - `NONSTD_TO_*` packing of overlay metadata into `var.nonstd` is effectively a private API.
- Study notes:
  - Read this before deep-diving `pxafb.c`; many helper functions make more sense once descriptor layout and state fields are visible.
  - The doubled descriptor arrays explain the branch/pan logic in the main driver.
