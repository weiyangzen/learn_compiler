# Research: sources/bpf-next/include/dt-bindings/dma/sun4i-a10.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/sun4i-a10.h`
Purpose: selects DMA channel class for Allwinner sun4i A10. Important symbols are `SUN4I_DMA_NORMAL` and `SUN4I_DMA_DEDICATED`. Dependencies/integration: DT channel specs can indicate whether a transfer should use general-purpose or dedicated DMA resources. Risks/study notes: trivial enum, but choosing the wrong class can break hardware routing expectations.
