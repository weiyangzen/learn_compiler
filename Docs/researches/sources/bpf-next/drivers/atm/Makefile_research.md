# Research: sources/bpf-next/drivers/atm/Makefile

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/atm/Makefile`
Purpose: kbuild glue for ATM drivers in this subset. Important symbols/config: `obj-$(CONFIG_ATM_SOLOS) += solos-pci.o`. Dependencies/integration: ties the Kconfig symbol directly to a single translation unit; `solos-attrlist.c` is not compiled separately because it is textually included by `solos-pci.c`. Risks: any additional source split would require Makefile updates because only one object is listed. Study notes: this file confirms that all visible Solos functionality is packaged through `solos-pci.o`.
