# Research: sources/bpf-next/arch/mips/include/asm/dma-mapping.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dma-mapping.h`
- Purpose: arch hook returning custom DMA ops when needed.
- Important symbols/config: `jazz_dma_ops` extern and `get_arch_dma_ops()` returning it only for `CONFIG_MACH_JAZZ`, else `NULL`.
- Dependencies/integration/risk: depends on `linux/swiotlb.h`; null means generic direct/SWIOTLB path. Study note: Jazz is a special DMA controller architecture, not normal ISA DMA.
