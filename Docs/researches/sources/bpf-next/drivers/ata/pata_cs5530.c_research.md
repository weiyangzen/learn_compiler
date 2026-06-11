# Research: sources/bpf-next/drivers/ata/pata_cs5530.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cs5530.c`
- Purpose/integration: Libata BMDMA driver for the Cyrix/NS/AMD CS5530 companion, with chipset initialization spread across multiple PCI functions and per-port timing registers located near the BMDMA window.
- Key symbols/config: `cs5530_port_base()` derives the timing register block from `bmdma_addr`; `cs5530_set_piomode()` and `cs5530_set_dmamode()` write 32-bit timing words, with the DMA path tracking the last programmed device in `ap->private_data`; `cs5530_qc_issue()` reloads DMA timing only when switching between UDMA and MWDMA devices.
- Risks/study notes: `cs5530_init_chip()` walks all Cyrix PCI devices to find master/legacy functions and programs a large set of bridge registers, so probe depends on broader platform topology; Palmax DMI detection downgrades the secondary port to PIO-only.
