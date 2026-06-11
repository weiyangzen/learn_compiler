# Research: sources/bpf-next/arch/x86/include/asm/dma-mapping.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/dma-mapping.h`
- Purpose: exposes active x86 DMA mapping ops pointer.
- Important symbols: global `dma_ops`, `get_arch_dma_ops()`.
- Dependencies/integration: used by generic DMA layer to obtain arch implementation.
- Risks/study notes: tiny but central indirection point.
