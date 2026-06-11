# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oclass.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oclass.h`
Constructor/class descriptor types. `nvkm_sclass` describes one exposed class range and constructor; `nvkm_oclass` is the fully resolved construction context carrying parent/client/engine/object/handle info. Integration role is bridging class discovery to concrete object creation. No behavior here, but it is ABI-adjacent because class IDs and version ranges are externally visible.
