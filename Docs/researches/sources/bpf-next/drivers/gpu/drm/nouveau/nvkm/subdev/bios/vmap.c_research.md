# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/vmap.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/vmap.c`
Purpose: parses voltage map / parameter map tables from BIT `'P'`. Important symbols: `nvbios_vmap_table/parse/entry/entry_parse`; version `0x10` and `0x20` expose ranges and argument arrays, with `0x20` adding `mode` and `link`. Dependencies/integration: likely used by voltage or clock policy code outside this slice. Risks/study: semantics of `arg[]` fields are not evident here; version handling is narrow.
