# Research: sources/bpf-next/include/dt-bindings/dma/dw-dmac.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/dw-dmac.h`
Purpose: DesignWare DMAC protection attribute bits for DT configuration. Important symbols are `DW_DMAC_HPROT1_PRIVILEGED_MODE`, `_BUFFERABLE`, and `_CACHEABLE`, mapping onto AHB `HPROT[3:1]`. Dependencies/integration: DMA clients can pass these flags via DT to influence bus protection/control attributes. Risks/study notes: bitwise-combinable flags; the semantics are security/cacheability related, so misuse can cause subtle access-policy or coherency issues.
