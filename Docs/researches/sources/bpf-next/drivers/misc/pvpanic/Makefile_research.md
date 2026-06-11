# Research: sources/bpf-next/drivers/misc/pvpanic/Makefile

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/Makefile`
- Purpose: build wiring for pvpanic core plus MMIO/PCI frontends.
- Important symbols: `obj-$(CONFIG_PVPANIC_MMIO)` and `obj-$(CONFIG_PVPANIC_PCI)`.
- Dependencies: both transport configs pull in `pvpanic.o`.
- Integration role: ensures the common implementation is linked once per enabled transport module/builtin target.
- Risks: none visible; standard split-object composition.
- Study notes: helpful for understanding that `pvpanic.c` is transport-agnostic.
