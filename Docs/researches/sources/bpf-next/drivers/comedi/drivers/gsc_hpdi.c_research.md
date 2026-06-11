# Research: sources/bpf-next/drivers/comedi/drivers/gsc_hpdi.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/gsc_hpdi.c`
PCI Comedi driver for GSC HPDI high-speed parallel digital boards, combining board-local FIFO/interrupt registers with PLX9080 DMA chaining (`plx9080.h`) for receive-mode streaming DIO. Core pieces are the board register map, DMA descriptor ring setup in `gsc_hpdi_setup_dma_descriptors()`, interrupt/DMA draining in `gsc_hpdi_interrupt()` and `gsc_hpdi_drain_dma()`, and command validation for fixed 32-channel ordered scans. Integration role is a single `COMEDI_SUBD_DIO` command-capable subdevice; risks are explicit and substantial: transmit is unsupported, overrun handling is mostly reactive, descriptor logic depends on exact FIFO/DMA behavior, and attach has many resource-allocation failure points across IRQ, coherent buffers, descriptor alignment, and PLX init.
