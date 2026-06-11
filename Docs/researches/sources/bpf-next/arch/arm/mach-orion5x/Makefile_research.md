# Research: sources/bpf-next/arch/arm/mach-orion5x/Makefile

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/Makefile`
Purpose: object selection for Orion5x machine support. It always builds common platform pieces (`common.o`, `pci.o`, `irq.o`, `mpp.o`) and conditionally adds board setup files based on Kconfig symbols. Integration role: build glue corresponding directly to `Kconfig` options. Risks/study: `LINKSTATION_PRO` reuses `kurobox_pro-setup.o`, so changes there affect two machines.
