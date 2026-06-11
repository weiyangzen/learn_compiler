# Research: sources/bpf-next/arch/arm/mm/dma-mapping-nommu.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/dma-mapping-nommu.c`
Purpose: minimal DMA cache-maintenance and `dma_coherent` setup for ARM builds without full MMU DMA remapping support. Important symbols/config: `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_setup_dma_ops()`, with special `CONFIG_CPU_V7M` handling that treats no-cache systems as effectively coherent via `cacheid`; otherwise coherence falls back to whether `CR_M` says MMU/MPU is active. Integration/risk/study notes: depends on private cache hooks from `dma.h`, outer-cache helpers, and CP15 `get_cr()`; study this as the small baseline against the full `dma-mapping.c` implementation, especially its simple assumption that uncached/no-MMU systems are coherent enough for DMA.
