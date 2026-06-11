# Research: sources/bpf-next/drivers/ata/pata_it8213.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_it8213.c`
Single-port PCI driver for the ITE IT8213, described as ICH/PIIX-like for timing layout but with different cable detection and no secondary channel.

- Important symbols: `it8213_pre_reset()` uses PCI enable bit `0x41:0x80`; `it8213_cable_detect()` interprets config byte `0x42` bit 1 with a note that early docs were wrong.
- Timing/config: `it8213_set_piomode()` and `it8213_set_dmamode()` mimic PIIX-style timing programming through registers `0x40/0x42/0x44/0x48/0x4a/0x54`, including UDMA clock selection and MWDMA-via-PIO timing fallback.
- Integration role: `it8213_init_one()` supplies one real `ata_port_info` plus `ata_dummy_port_info` for the nonexistent second channel, then uses `ata_pci_bmdma_init_one()`.
- Risks/study notes: MWDMA timing path depends on required matching PIO mode and can force DMA-only behavior if drive PIO capability is lower; comments emphasize reverse semantics vs ICH/PIIX for some control bits.
