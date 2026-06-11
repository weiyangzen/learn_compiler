# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/falcon.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/falcon.h`
Engine-side Falcon wrapper. `struct nvkm_falcon` embeds `nvkm_engine` plus firmware memory/core state, mutexes, code/data limits, and a rich `nvkm_falcon_func` table for reset/bind/load/intr behavior; inline register accessors offset through `falcon->addr`. This is the per-engine hardware view paired with the higher-level Falcon framework in `core/falcon.h`. Study note: `owner` vs `user` matters for logging and shared-falcon usage.
