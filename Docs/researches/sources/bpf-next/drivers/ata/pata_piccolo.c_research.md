# Research: sources/bpf-next/drivers/ata/pata_piccolo.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_piccolo.c`
Small PCI driver for Toshiba Piccolo controllers, essentially a chipset-specific timing layer on top of generic libata BMDMA support. Important symbols are `tosh_set_piomode()` and `tosh_set_dmamode()` which program fixed PCI registers `0x50` and `0x5C`, plus the single-port `ata_tosh_init_one()` setup. It depends on PCI config space and libata BMDMA helpers; integration uses `ata_pci_bmdma_init_one()` with one real port and one dummy port info entry. Risks/study notes: cable detection is `ata_cable_unknown`, the driver assumes controller register semantics entirely from tables, and it intentionally exposes only one active port “for the moment”.
