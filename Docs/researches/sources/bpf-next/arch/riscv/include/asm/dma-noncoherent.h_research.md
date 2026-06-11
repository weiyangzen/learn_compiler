# Research: sources/bpf-next/arch/riscv/include/asm/dma-noncoherent.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/dma-noncoherent.h`
Declares pluggable non-standard cache-maintenance ops for noncoherent DMA and the registration function. Integration is platform-specific DMA; the risk is that missing or incorrect cache op registration breaks coherency guarantees outside standard CMO support.
