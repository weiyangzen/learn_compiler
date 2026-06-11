# Research: sources/bpf-next/drivers/ata/pata_parport/Makefile

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/Makefile`
Build glue for the parallel-port ATA subsystem. It always builds `pata_parport.o` when `CONFIG_PATA_PARPORT` is enabled, and conditionally adds one object per protocol Kconfig symbol. Dependencies are purely Kbuild/Kconfig naming conventions. Study note: the file shows the subsystem split clearly: one shared core plus many protocol backends.
