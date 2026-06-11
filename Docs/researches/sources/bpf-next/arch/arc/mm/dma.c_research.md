# Research: sources/bpf-next/arch/arc/mm/dma.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/dma.c`
Purpose: ARC glue for generic non-coherent DMA APIs. Important symbols are `arch_dma_prep_coherent`, `arch_sync_dma_for_device`, `arch_sync_dma_for_cpu`, and `arch_setup_dma_ops`; cache actions are selected by DMA direction and IOC/coherent-device state. Dependencies are exported `dma_cache_*` functions from `cache.c`, generic DMA map ops, and the global `ioc_enable`. Integration role: this is the architecture handoff between the Linux DMA API and ARC cache coherency mechanisms. Risk/study note: behavior differs sharply between coherent and non-coherent devices, so correctness depends on DT/device `dma-coherent` state and early IOC setup being consistent.
