# Research: sources/bpf-next/arch/sparc/include/asm/dma-mapping.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/dma-mapping.h`
Purpose: arch DMA ops accessor. Important symbols: global `dma_ops`, `get_arch_dma_ops()`. Dependencies: `CONFIG_SPARC64`, generic DMA API. Integration role: tells generic code that SPARC64 uses global arch DMA ops while SPARC32 uses per-device ops. Risks/study notes: subtle split matters when tracing DMA behavior across 32/64-bit code.
