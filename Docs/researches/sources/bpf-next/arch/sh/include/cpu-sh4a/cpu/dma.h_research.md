# Research: sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/dma.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/dma.h`
Compile-time DMAC IRQ/base-address map for multiple SH4A subtypes, using `evt2irq()` from `<linux/sh_intc.h>`. It exports channel-completion and DMA-error IRQ constants plus one or two controller base addresses; the integration point is low-level DMA platform code, and the main risk is subtype-specific divergence hidden behind preprocessor branches.
