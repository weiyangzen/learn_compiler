# Research: sources/bpf-next/drivers/ata/pata_ns87410.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_ns87410.c`
PIO-only PCI driver for National Semiconductor 87410, with per-channel timing programming and lazy reload on command issue.

- Important symbols: `ns87410_pre_reset()` gates ports using config bytes `0x43` and `0x47`; `ns87410_set_piomode()` computes timing via `ata_timing_compute()` and encodes setup/recovery/active into per-channel register `0x40 + 4*port`.
- Runtime model: like MPIIX, current channel timing is tracked in `ap->private_data`; `ns87410_qc_issue()` reloads if the next command targets a different device.
- Integration role: uses `ata_pci_sff_init_one()` with `ATA_PIO3` capability, custom `qc_issue`, and no DMA hooks.
- Risks/study notes: timing arrays `activebits` and `recoverbits` are controller-specific compressions rather than direct cycles; only data-port timing is said to be affected.
