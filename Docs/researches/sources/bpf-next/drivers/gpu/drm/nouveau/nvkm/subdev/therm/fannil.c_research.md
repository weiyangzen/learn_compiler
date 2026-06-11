# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fannil.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fannil.c`
- Purpose: dummy fan backend for boards without controllable fan hardware.
- Important symbols/deps: `nvkm_fannil_create()`, `nvkm_fannil_get/set()`.
- Integration/risk/study notes: both operations return `-ENODEV`, allowing higher layers to degrade gracefully while still instantiating a `fan` object.
