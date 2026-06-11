# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/priv.h

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/priv.h`
- Purpose: private PMU interface contract for this subdirectory.
- Important symbols/deps: `struct nvkm_pmu_func`, `struct nvkm_pmu_fwif`, exported helpers for GT215/GF100/GM200/GM20B paths, and PMU constructor declarations.
- Integration/risk/study notes: this is the key table-driven abstraction layer; per-chip files mostly fill `nvkm_pmu_func` and `nvkm_pmu_fwif`. Study it first to understand which hooks are optional and where firmware loading plugs in.
