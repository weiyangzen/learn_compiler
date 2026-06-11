# Research: sources/bpf-next/drivers/ata/pata_radisys.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_radisys.c`
Single-channel Radisys PIIX-like PCI driver with shared PIO/MWDMA timing registers but separate UDMA enable/mode control. Key pieces are `radisys_set_piomode()`, `radisys_set_dmamode()`, and `radisys_qc_issue()` which lazily reloads timings when switching devices, using `ap->private_data` to remember the current programming target. It depends on PCI config space, libata BMDMA, and a small device table for the R82600 controller family. Study notes: UDMA timing is not treated as fully shared but PIO/MWDMA timing is, so device switching still matters; cable detection is unknown, and only one port profile is exposed.
