# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/sw.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/sw.h`
Software engine wrapper. `struct nvkm_sw` is just a generic engine plus a channel list; `nvkm_sw_mthd()` suggests software-method interception keyed by chid/subc/method/data. Integration role is handling class-specific software methods alongside hardware channels. Risk is that software methods can participate in user command streams, so dispatch correctness matters.
