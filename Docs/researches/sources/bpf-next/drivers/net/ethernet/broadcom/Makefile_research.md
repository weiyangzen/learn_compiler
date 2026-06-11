# Research: sources/bpf-next/drivers/net/ethernet/broadcom/Makefile

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/Makefile`
- Purpose: top-level object list for Broadcom Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_BCMASP) += asp2/` is the relevant line for this subset; other lines map config symbols to driver objects/directories.
- Dependencies: driven entirely by Kconfig symbols.
- Integration role: this is the handoff from `CONFIG_BCMASP` to the ASP 2.0 subdirectory build.
- Risks: none in runtime terms; changes here affect which objects are linked.
- Study notes: the ASP driver is directory-scoped, so internal object composition is delegated to `asp2/Makefile`.
