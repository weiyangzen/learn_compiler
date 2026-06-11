# Research: sources/bpf-next/arch/arm/mach-footbridge/ebsa285-pci.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/ebsa285-pci.c`
- Purpose: EBSA285-specific PCI controller registration and IRQ routing.
- Important symbols: `ebsa285_map_irq()` with special-case CONTAQ 82C693 function routing, `ebsa285_pci`, `ebsa285_init_pci()`.
- Dependencies/integration/risk: integrates generic `dc21285_*` host logic with machine-type check; IRQ routing is table-driven and legacy-chip-specific.
