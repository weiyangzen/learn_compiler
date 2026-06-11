# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_dma.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dma.c`
- **Purpose/integration:** Owns coherent DMA buffers and the bridge-side RISC program. `mantis_risc_program()` builds a looping write/IRQ descriptor chain over a 64 KiB buffer, `mantis_dma_start()` arms the hardware and unmasks `MANTIS_INT_RISCI`, and `mantis_dma_xfer()` feeds completed TS blocks into the DVB demux (`dvb_dmx_swfilter` or `_204`).
- **Risks/study notes:** Buffer geometry is fixed: 64 KiB total, four 16 KiB logical blocks, 2 KiB DMA transactions. `busy_block` comes from IRQ status high bits, so DMA correctness depends on that encoding matching `RISC_STATUS(line)`. There is no explicit bounds/assertion check that the generated RISC program still fits `PAGE_SIZE`; the comment documents the assumption.
