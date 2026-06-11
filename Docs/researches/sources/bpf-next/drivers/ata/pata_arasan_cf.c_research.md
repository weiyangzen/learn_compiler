# Research: sources/bpf-next/drivers/ata/pata_arasan_cf.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_arasan_cf.c`
- Purpose/integration: Platform libata driver for the Arasan CompactFlash controller in True IDE mode only, with custom interrupt handling and an external DMA-engine based data path layered over ATA taskfile operations.
- Key symbols/config: `struct arasan_cf_dev` holds MMIO base, completions, workqueues, DMA channel state, and current `qc`; `cf_init()/cf_exit()` manage clock, mode, and shared global IRQ enables; `data_xfer()/sg_xfer()/dma_xfer()` pump FIFO chunks via DMAengine; quirks come from `struct arasan_cf_pdata` and can disable PIO/MWDMA/UDMA capabilities.
- Risks/study notes: DMA completion is split across controller IRQs, workqueues, and delayed polling of ATA BUSY/DRQ, so ordering bugs are plausible; the probe falls back to PIO-only when IRQ setup fails; controller IRQ registers are shared with XD hardware, so mask handling is critical.
