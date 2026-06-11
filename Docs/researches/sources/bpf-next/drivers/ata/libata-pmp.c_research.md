# Research: sources/bpf-next/drivers/ata/libata-pmp.c

Source group: `group-001044-e07ece2b198f`
Grouped report: `Docs/researches/groups/group-001044-e07ece2b198f_research.md`

## `sources/bpf-next/drivers/ata/libata-pmp.c`
Purpose: SATA Port Multiplier support layer. It implements PMP register access, PMP attachment/detachment/configuration, downstream link setup/quirks, and PMP-aware recovery on top of the generic EH core.

- Important symbols/configuration: exported ops table `sata_pmp_port_ops`, PMP register I/O (`sata_pmp_read`, `sata_pmp_write`, `sata_pmp_scr_read/write`), GSCR handling (`sata_pmp_read_gscr`, `sata_pmp_configure`), link allocation (`sata_pmp_init_links`), vendor/device quirk table in `sata_pmp_quirks`, PMP recovery pipeline (`sata_pmp_eh_recover_pmp`, `sata_pmp_eh_recover`, `sata_pmp_error_handler`), command-switching defer policy (`sata_pmp_qc_defer_cmd_switch`).
- Dependencies: ATA internal command execution (`ata_exec_internal`), generic EH helpers from `libata-eh.c` (`ata_eh_reset`, `ata_eh_recover`, `ata_eh_detach_dev`, `ata_eh_finish`, `ata_ehi_hotplugged`), SATA SCR/LPM helpers (`sata_link_scr_lpm`, `sata_scr_write`, `sata_link_hardreset`), transport-layer link registration (`ata_tlink_add/delete`).
- Integration role: extends one host link into multiple fan-out links, injects PMP-specific reset ops, and mediates between upstream host recovery and downstream per-port fault handling/hotplug.
- Risks: PMP behavior is heavily quirked by vendor/devid; recovery has two retry axes (whole PMP vs per-downstream link); notifications are temporarily disabled during recovery to avoid interference; failed PMP recovery detaches the multiplier and can collapse all downstream topology.
- Study notes: read `sata_pmp_attach()` first for topology setup, then `sata_pmp_eh_recover()` for runtime behavior; `link->pmp` identifies downstream port numbers, with control port special-cased; quirks frequently force `NO_SRST`, `NO_LPM`, or assumed class codes because some hardware misreports state.
