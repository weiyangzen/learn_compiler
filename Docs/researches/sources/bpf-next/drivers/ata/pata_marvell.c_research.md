# Research: sources/bpf-next/drivers/ata/pata_marvell.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_marvell.c`
Legacy-mode Marvell PATA driver for chips that also expose SATA/AHCI behavior, with minimal custom logic to determine whether the legacy PATA function is active.

- Important symbols: `marvell_pata_active()` checks BAR5 register `0x0C` on device `0x6145` to see if the PATA port is enabled; `marvell_pre_reset()` suppresses probing when that port is inactive.
- Cable handling: `marvell_cable_detect()` treats port 0 as PATA via BMDMA status bit 0 and port 1 as a SATA-mapped logical port.
- Integration role: `marvell_init_one()` publishes two `ata_port_info` variants, one capped at UDMA5 for PATA and one at UDMA6 for the SATA-mapped port; if AHCI is built and PATA is inactive, probe defers to the AHCI driver.
- Risks/study notes: non-6145 devices default to “active” because detection is unknown; the comments admit this legacy mode does not fully use hardware capability.
