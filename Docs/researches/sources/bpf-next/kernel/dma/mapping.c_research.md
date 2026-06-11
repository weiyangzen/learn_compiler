# Research: sources/bpf-next/kernel/dma/mapping.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/dma/mapping.c`
- Purpose: central arch-independent DMA API glue for mapping/unmapping, coherent allocation/free, sync, mmap/sgtable export, mask handling, and noncontiguous/page-based DMA helpers.
- Important symbols/config: `dma_go_direct()` decides direct vs IOMMU vs per-ops path; managed resource wrapper uses `struct dma_devres`, `dmam_alloc_attrs()`, `dmam_free_coherent()`; many paths are gated by `CONFIG_DMA_NEED_SYNC`, `CONFIG_MMU`, `CONFIG_DMA_API_DEBUG`, `CONFIG_DMA_OPS_BYPASS`, `CONFIG_ARCH_HAS_*`.
- Dependencies/integration: dispatches through `get_dma_ops(dev)`, `use_dma_iommu(dev)`, direct DMA helpers from `direct.h`, IOMMU DMA helpers, devres, tracepoints (`trace/events/dma.h`), debug hooks, and KMSAN poisoning/unpoisoning.
- Risks/study notes: control flow is highly backend-dependent and mixes policy with instrumentation; many APIs reject invalid coherence/mask/MMIO combinations early; `dma_free_attrs()` warns in IRQ-off context because backend `free()` may sleep/vunmap; error conventions differ (`dma_map_sg_attrs()` converts negative internal errors to `0`, `dma_map_sgtable()` preserves them).
