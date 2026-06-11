# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_dbdma.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_dbdma.h`
Descriptor-based DMA controller definition header for later Alchemy parts. It declares global/channel/descriptor structs (`dbdma_global_t`, `au1x_dma_chan_t`, `au1x_ddma_desc_t`), command/status bitfields, SoC-specific device IDs, descriptor pointer/address macros, runtime device/channel tables, and the exported DBDMA management API (`chan_alloc`, ring alloc, put/get buffers, start/stop/reset, custom device registration). Dependencies are generic kernel types/spinlocks plus external controller code; integration-wise this is the full programming model for Au1550/Au1200/Au1300 descriptor DMA. Risks/study notes: descriptor alignment and physical-pointer encoding are critical, command semantics are dense, and custom device IDs are encoded into a special namespace via macros.
