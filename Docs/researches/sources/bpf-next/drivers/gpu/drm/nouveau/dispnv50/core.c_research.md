# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.c`
- Purpose: generic core-channel lifecycle and GPU-generation dispatch. `nv50_core_new()` probes supported EVO core channel classes with `nvif_mclass()` and selects the matching `core*new()` implementation; `nv50_core_del()` destroys the DMA channel and frees the object.
- Important symbols: the ordered `cores[]` table is the compatibility map from hardware class constants to constructor functions. Integration role: this is the top-level bridge from `disp.c` into generation-specific core backends. Risk/study note: class ordering matters because first supported match wins.
