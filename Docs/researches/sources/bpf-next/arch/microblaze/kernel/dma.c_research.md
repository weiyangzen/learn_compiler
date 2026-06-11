# Research: sources/bpf-next/arch/microblaze/kernel/dma.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/dma.c`
Defines direct-mapped DMA cache maintenance via `arch_sync_dma_for_device()` and `arch_sync_dma_for_cpu()`, both delegating to cache flush/invalidate by direction. It depends on `asm/cacheflush.h` and assumes physical addresses map correctly to those cache ops; that direct-mapped assumption is the key integration constraint.
