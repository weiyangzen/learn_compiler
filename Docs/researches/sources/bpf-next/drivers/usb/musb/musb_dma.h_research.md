# Research: sources/bpf-next/drivers/usb/musb/musb_dma.h

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_dma.h`
- Purpose: Generic DMA abstraction layer for MUSB core and backend implementations.
- Important symbols:
  - `enum dma_channel_status`.
  - `struct dma_channel`, `struct dma_controller`.
  - Capability macros keyed off Kconfig and platform quirks: `musb_dma_cppi41`, `musb_dma_inventra`, `is_cppi_enabled`, etc.
  - Backend factory prototypes.
- Dependencies/integration:
  - Core uses this abstraction to avoid backend-specific logic in normal transfer paths.
  - Backends must implement channel alloc/program/abort and optional compatibility filtering.
- Risks:
  - API is intentionally thin; backend-specific semantics like short-packet handling are not encoded strongly.
  - Mixed compile-time/runtime capability checks require discipline.
- Study notes:
  - Read alongside `musb_core.c` and backend source to understand how endpoint transfers switch between PIO and DMA.
