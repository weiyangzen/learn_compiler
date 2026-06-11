# Research: sources/bpf-next/drivers/mtd/maps/Makefile

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/Makefile`
- Build manifest for mapping drivers. Notable composition is `physmap.o := physmap-core.o` with optional `physmap-versatile.o`, `physmap-gemini.o`, and `physmap-ixp4xx.o` helpers; `map_funcs.o` is only built when `CONFIG_MTD_COMPLEX_MAPPINGS=y`.
- Integration note: the file shows the layering pattern clearly: board/chipset map drivers expose a `map_info`, then generic chip probes bind on top.
