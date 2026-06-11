# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/bsp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/bsp.h`
Prototype header for BSP engine creation. It depends on `engine/xtensa.h` and exports `g84_bsp_new()`, meaning BSP is implemented as or atop the Xtensa engine model for at least this generation. No local behavior beyond constructor exposure.
