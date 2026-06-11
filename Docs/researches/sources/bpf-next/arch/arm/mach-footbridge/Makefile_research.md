# Research: sources/bpf-next/arch/arm/mach-footbridge/Makefile

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/Makefile`
- Purpose: build map for FootBridge objects.
- Important symbols/config: always builds common/ISA/DMA support; conditionally includes `dc21285.o`, `ebsa285.o`, `netwinder-hw.o`, timer variants, and PCI helpers based on board configs and `CONFIG_PCI`.
- Dependencies/integration/risk: object composition shows architecture split between shared bridge logic and board-specific glue; missing config combinations would quietly drop required timer or PCI code.
