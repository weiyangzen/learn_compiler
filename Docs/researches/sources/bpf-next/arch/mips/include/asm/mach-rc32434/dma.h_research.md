# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/dma.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/dma.h`
Purpose: DMA engine descriptor and channel register definition for RC32434. Important symbols are `struct dma_desc`, `struct dma_reg`, `struct dma_channel`, descriptor control/status bits, channel-mode values, and the channel index assignments for Ethernet/FIFO/PCI paths; it depends on `rb.h` for basic types. Integration is the ABI between DMA-capable drivers and the on-chip engine; risks are physical-address assumptions in descriptors and raw bitfield composition without helper setters.
