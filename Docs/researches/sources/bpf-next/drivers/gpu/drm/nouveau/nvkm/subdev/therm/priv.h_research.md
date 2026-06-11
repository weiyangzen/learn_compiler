# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/priv.h

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/priv.h`
- Purpose: private thermal subsystem declarations.
- Important symbols/deps: defines `struct nvkm_fan`, `struct nvkm_therm_func`, constructors, fan/sensor helpers, and exported per-generation utility hooks.
- Integration/risk/study notes: this header explains the layering: generic core + fan/sensor helpers + chip-provided function hooks. It is the best entry point for reading the thermal subsystem.
