# Research: sources/bpf-next/arch/arm/include/asm/mach/dma.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/mach/dma.h`
Purpose: interface between generic ARM DMA layer and backend controllers. Important structures are `struct dma_ops` and `struct dma_struct`, plus `isa_dma_add()`. Integration role is legacy per-channel DMA management abstraction for arch backends. Risks/study: API is stateful and old-style; scatter-gather and single-buffer members coexist in one mutable structure.
