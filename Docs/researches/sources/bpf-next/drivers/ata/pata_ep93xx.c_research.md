# Research: sources/bpf-next/drivers/ata/pata_ep93xx.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_ep93xx.c`
- Purpose/integration: Highly customized platform libata driver for Cirrus EP93xx PATA, implementing software-timed PIO register strobes and optional DMAengine-backed UDMA transfers instead of relying on generic ATA register semantics.
- Key symbols/config: `struct ep93xx_pata_data` stores MMIO base, calculated `ata_timing`, IORDY use, and separate RX/TX DMA channels; many `ata_sff` callbacks are reimplemented (`tf_load`, `tf_read`, `exec_command`, `dev_select`, `softreset`, `data_xfer`, `bmdma_*`); probe decides max UDMA from `soc_device_match(ep93xx_soc_table)` and only enables UDMA when both DMA channels exist.
- Risks/study notes: timing loops assume a 200 MHz CPU and approximate delays in software, so marginal hardware timing is a central study point; MWDMA is absent despite DMAengine usage; reset/device-detect logic is local and more complex than standard libata paths.
