# Research: sources/bpf-next/drivers/media/pci/mantis/Makefile

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/Makefile`
- Purpose: object composition for Mantis core, Mantis boards, and Hopper boards.
- Important symbols: `mantis_core-objs`, `mantis-objs`, `hopper-objs`, `obj-$(CONFIG_...)`, extra include path to `drivers/media/dvb-frontends/`.
- Dependencies: Kconfig symbols decide which composite modules are built.
- Integration role: maps source files to final kernel modules and ensures frontend headers are visible.
- Risks: object grouping implies shared symbols across split modules; include-path dependency is manual.
- Study notes: Hopper is a separate module from generic `mantis`, but both reuse `mantis_core`.
