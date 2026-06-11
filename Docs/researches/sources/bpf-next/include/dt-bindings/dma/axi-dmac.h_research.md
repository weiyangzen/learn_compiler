# Research: sources/bpf-next/include/dt-bindings/dma/axi-dmac.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/axi-dmac.h`
Purpose: simple enum for AXI DMAC bus endpoint types. Important symbols are `AXI_DMAC_BUS_TYPE_AXI_MM`, `_AXI_STREAM`, and `_FIFO`. Dependencies/integration: DT channel descriptions likely use these values so the DMA driver understands source/destination bus semantics. Risks/study notes: small field-value namespace; incorrect type selection changes transfer protocol assumptions rather than channel number.
