# Research: sources/bpf-next/arch/arm/mach-footbridge/netwinder-pci.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/netwinder-pci.c`
- Purpose: NetWinder-specific PCI host registration and slot-based IRQ routing.
- Important symbols: `netwinder_map_irq()`, `netwinder_pci`, `netwinder_pci_init()`.
- Dependencies/integration/risk: routing is hard-coded by slot number, not vendor/device; unknown slots log errors and get IRQ 0.
