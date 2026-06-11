# Research: sources/bpf-next/arch/alpha/include/asm/dma-mapping.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/dma-mapping.h`
Purpose: selects Alpha’s DMA mapping ops. Key symbols: external `alpha_pci_ops`, `get_arch_dma_ops()`. Depends on `struct dma_map_ops`; role is a tiny arch hook into generic DMA APIs. Risks/study: all behavior lives in the referenced ops table, not here.
