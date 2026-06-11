# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1000_dma.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1000_dma.h`
Classic Au1000 DMA controller API and register map. It defines per-channel mode/count/address register offsets, DMA mode bits and device IDs, `struct dma_chan`, public allocation APIs, a global spinlock, and a set of inline helpers for enabling buffers, starting/stopping, programming modes/addresses/counts, and reading residue/status. Dependencies include MMIO, spinlocks, delays, and an out-of-line `dma.c`; integration role is the direct control surface for the non-descriptor Au1000 DMA engine. Risks/study notes: channel validity is runtime-checked, stop/disable depends on polling `DMA_HALT`, and APIs assume intimate knowledge of FIFO width, direction, and physical addresses.
