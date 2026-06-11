# Research: sources/bpf-next/arch/arm/kernel/dma.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/dma.c`
Purpose: front-end for legacy ARM ISA-style DMA channel management. Important symbols/config: global `dma_spin_lock`, `dma_chan[]`, `isa_dma_add()`, `request_dma/free_dma`, setters for SG/address/count/mode, enable/disable, residue/speed helpers, and optional `/proc/dma` export. Dependencies/integration: delegates hardware behavior to per-channel `dma->d_ops`. Risks/study: older API style with loose validation; several paths `BUG()` or log loudly on misuse, and many operations assume caller serialized lifecycle correctly.
