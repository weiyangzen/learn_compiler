# Research: sources/bpf-next/arch/mips/alchemy/common/dbdma.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/dbdma.c`
Descriptor-based DMA manager for Au1550/Au1200/Au1300. It defines per-SoC device tables, dynamic/custom device registration, channel allocation, descriptor-ring allocation, submit/get APIs, start/stop/reset helpers, an IRQ handler, dump routines, and syscore suspend/resume save-restore.

Important symbols include `dbdev_tab`, `chan_tab_ptr[]`, `au1xxx_dbdma_chan_alloc`, `au1xxx_dbdma_ring_alloc`, `au1xxx_dbdma_put_source`, `au1xxx_dbdma_put_dest`, `dbdma_interrupt`, and `dbdma_setup()`. Integration role is a board-independent DMA engine abstraction for Alchemy peripherals, exported to drivers. Risks are substantial: heavy reliance on raw physical/KSEG mappings and descriptor bitfields, lazy initialization (`dbdma_initialized`), limited locking assumptions around ring producers/consumers, and coherence workarounds gated by `dma_default_coherent`.
