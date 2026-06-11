# Research: sources/bpf-next/arch/um/include/asm/dma.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/dma.h`
- Purpose: minimal DMA header for UML.
- Important symbols: `uml_physmem`, `MAX_DMA_ADDRESS`.
- Dependencies/integration: uses UML physical-memory base instead of hardware DMA windows.
- Risks/study notes: this is a compatibility definition, not a real DMA-controller model.
