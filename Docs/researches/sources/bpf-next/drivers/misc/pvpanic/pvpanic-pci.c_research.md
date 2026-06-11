# Research: sources/bpf-next/drivers/misc/pvpanic/pvpanic-pci.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic-pci.c`
- Purpose: PCI transport for pvpanic.
- Important symbols: Red Hat device ID `0x0011`, `pvpanic_pci_probe()`, `pvpanic_pci_driver`.
- Dependencies: managed PCI enable/iomap helpers and common `devm_pvpanic_probe()`.
- Integration role: maps BAR0 and reuses the common event-sending/sysfs logic from `pvpanic.c`.
- Risks: assumes BAR0 exists and is directly usable as the single-byte pvpanic register space.
- Study notes: very thin wrapper; most interesting behavior is in the common core.
