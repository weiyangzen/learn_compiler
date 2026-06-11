# Research: sources/bpf-next/arch/mips/include/asm/dma-direct.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dma-direct.h`
- Purpose: declares physical-to-DMA and DMA-to-physical translations for direct DMA mapping.
- Important symbols/config: `phys_to_dma()`, `dma_to_phys()`.
- Dependencies/integration/risk: integration point for generic DMA code; actual address translation rules are platform-specific and not visible here.
