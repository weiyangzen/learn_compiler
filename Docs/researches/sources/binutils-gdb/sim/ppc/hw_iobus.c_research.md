# Research: sources/binutils-gdb/sim/ppc/hw_iobus.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_iobus.c`
- Purpose/integration: minimal bus shim that forwards child programmed-I/O attachments into the parent address space after range translation.
- Important symbols/risks/study notes: `hw_iobus_attach_address_callback` is effectively the whole implementation; it validates `space == 0`, translates the bus base from the unit address, and re-attaches upstream. Study this as the simplest example of the device attach contract.
