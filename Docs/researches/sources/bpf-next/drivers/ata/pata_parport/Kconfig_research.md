# Research: sources/bpf-next/drivers/ata/pata_parport/Kconfig

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/Kconfig`
Kconfig menu defining which parallel-port IDE protocol modules are built under `PATA_PARPORT`. The important configuration surface is one tristate per protocol (`PATA_PARPORT_ATEN`, `..._BPCK`, `..._ON26`, etc.) plus the `PATA_PARPORT_EPATC8` boolean refinement for newer Shuttle chips. It integrates by gating the per-protocol objects compiled in `pata_parport/Makefile`. Study note: this file only describes protocol module selection; the shared bus/core driver is elsewhere and must also be enabled.
