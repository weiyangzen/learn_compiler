# Research: sources/bpf-next/include/asm-generic/dma-mapping.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/dma-mapping.h`
- Purpose: default arch DMA ops accessor returning no custom ops.
- Key symbols: `get_arch_dma_ops() -> NULL`.
- Dependencies/integration: lets DMA-mapping core detect absence of arch-specific `dma_map_ops`.
- Risks/study notes: only suitable where generic DMA mapping is sufficient.
