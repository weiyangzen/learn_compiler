# Research: sources/bpf-next/drivers/ata/pata_opti.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_opti.c`
PIO-only PCI driver for older Opti 621/621X controllers using “trapdoor” I/O register programming instead of normal PCI timing registers. Core symbols are `opti_write_reg()` for the unlock/program/relock sequence, `opti_set_piomode()` with precomputed timing tables keyed by detected clock, and `opti_pre_reset()` for enable-bit checks. It depends on raw ATA taskfile I/O through libata SFF and PCI device config probing; integration is via `ata_pci_sff_init_one()`. Risks/study notes: the programming sequence is pure hardware magic, address setup time is shared across paired devices, and there is no DMA support in this driver.
