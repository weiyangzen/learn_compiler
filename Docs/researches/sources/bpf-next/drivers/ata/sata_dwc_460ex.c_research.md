# Research: sources/bpf-next/drivers/ata/sata_dwc_460ex.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_dwc_460ex.c`
- Purpose: platform driver for Synopsys DesignWare SATA on AMCC 460ex-class systems, combining libata with Linux DMAengine and optional legacy DW DMA glue.
- Key symbols/config: `struct sata_dwc_device` and `struct sata_dwc_device_port` track controller state, active tags, DMA descriptors, and PHY; SCRs are memory-mapped and exposed through `sata_dwc_scr_read/write`; `sata_dwc_qc_issue()` handles both NCQ and non-NCQ, constructing DMAengine transfers in `dma_dwc_xfer_setup()`; interrupt path `sata_dwc_isr()` has separate handling for controller error, NEWFP (FPDMA start), NCQ completion, and non-NCQ completion.
- Dependencies/integration: platform/OF driver, optional `CONFIG_SATA_DWC_OLD_DMA` support, `phy` framework, `dma_request_chan()`/DMAengine, and libata SFF/BMDMA hooks; hardreset reenables interrupts and reprograms DMA controller state.
- Risks/study notes: comments admit NCQ is not handled correctly and queue depth is effectively constrained despite `ATA_FLAG_NCQ`; DMA completion requires two interrupt sources to align; the driver maintains its own `sactive_issued/queued`, making tag accounting a key study point.
