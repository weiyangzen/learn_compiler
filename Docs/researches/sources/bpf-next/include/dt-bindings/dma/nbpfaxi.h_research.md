# Research: sources/bpf-next/include/dt-bindings/dma/nbpfaxi.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/nbpfaxi.h`
Purpose: slave DMA flag bits for the NBPFAXI controller’s 2-cell DT specifier. Important symbols are request polarity/level flags `NBPF_SLAVE_RQ_HIGH`, `_LOW`, and `_LEVEL`. Dependencies/integration: DT nodes set the second `#dma-cells` value with these flags to describe external request signaling. Risks/study notes: polarity and level semantics are electrical/protocol-facing; combining incompatible flags could be meaningless, but the header leaves validation to consumers.
