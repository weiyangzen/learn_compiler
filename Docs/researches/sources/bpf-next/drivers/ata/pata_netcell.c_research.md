# Research: sources/bpf-next/drivers/ata/pata_netcell.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_netcell.c`
Tiny driver for Netcell “Revolution” PATA RAID hardware that mostly trusts onboard firmware but patches identify-data validity bits.

- Important symbols: `netcell_read_id()` wraps `ata_do_dev_read_id()` and forces word 85-87 validity by setting `ATA_ID_CSF_DEFAULT` bit `0x4000`.
- Integration role: generic `ata_bmdma_port_ops`, forced `ata_cable_80wire`, `ata_pci_bmdma_clear_simplex()`, then normal `ata_pci_bmdma_init_one()`.
- Capability config: exposes PIO4/MWDMA2/UDMA5 even though comments say firmware handles the real tuning.
- Risks/study notes: the only controller-specific correctness logic is identify-data repair; everything else assumes firmware is sane.
