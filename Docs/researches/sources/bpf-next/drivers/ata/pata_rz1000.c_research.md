# Research: sources/bpf-next/drivers/ata/pata_rz1000.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_rz1000.c`
Very conservative PCI driver for the buggy RZ1000/1001 family, whose main job is disabling chipset read-ahead and forcing PIO. Important symbols are `rz1000_fifo_disable()` for the mandatory workaround, `rz1000_set_mode()` which pins devices to PIO0 semantics, and resume-time reapplication in `rz1000_reinit_one()`. It depends on PCI config access and plain libata SFF operations; integration uses `ata_pci_sff_init_one()` only if the workaround succeeds. Risks/study notes: the driver intentionally sacrifices performance for safety, and resume failure triggers `panic("rz1000 fifo")`, reflecting that continued operation without the workaround is treated as data-loss risk.
