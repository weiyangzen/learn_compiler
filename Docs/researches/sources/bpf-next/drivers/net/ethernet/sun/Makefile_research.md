# Research: sources/bpf-next/drivers/net/ethernet/sun/Makefile

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/Makefile`
- Purpose: object list for Sun network drivers keyed off Kconfig symbols.
- Important symbols/configuration: `obj-$(CONFIG_...)` lines map each enabled driver to its module/object, e.g. `sunhme.o`, `cassini.o`, `niu.o`.
- Dependencies: directly coupled to symbol names from `sun/Kconfig`.
- Integration role: standard kernel build glue; no logic beyond object selection.
- Study note: `SUNVNET_COMMON` is split into a shared object plus dependent `sunvnet.o` / `ldmvsw.o`, matching the Kconfig layering.
