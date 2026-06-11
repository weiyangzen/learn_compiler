# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/mxm.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/mxm.c`
Purpose: parses MXM mapping tables and provides fallback hardcoded connector mappings for older chips. Important symbols: `mxm_table()`, `mxm_sor_map()`, `mxm_ddc_map()`, plus chipset-specific static mapping arrays. Dependencies/integration: BIT `'x'` and BIOS version/chipset fields; likely used in laptop MXM display routing. Risks/study: hardcoded fallback tables are heuristic and chipset-limited; unsupported chips only warn and return zero mappings.
