# Research: sources/bpf-next/drivers/usb/musb/cppi_dma.h

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/cppi_dma.h`
- Purpose: Shared type/constant definitions for TI CPPI and CPPI41 DMA backends.
- Important symbols:
  - Hardware state RAM layouts: `cppi_tx_stateram`, `cppi_rx_stateram`.
  - Descriptor format/flags: `struct cppi_descriptor`, `CPPI_*`.
  - Controller/channel structs: `cppi_channel`, `cppi`, `cppi41_dma_channel`.
- Dependencies/integration:
  - Bridges generic `musb_dma.h` abstractions and TI-specific DMA engines.
  - CPPI41 channel stores both generic `dma_channel` and Linux DMAEngine state (`dma_chan`, cookie).
- Risks:
  - Hardware-facing layouts and alignment are ABI-sensitive.
  - `cppi41_dma_channel` mixes transport state, endpoint binding, and workaround state (`usb_toggle`, `tx_zlp`).
- Study notes:
  - Header shows legacy CPPI and newer CPPI41 coexist under one interface family.
