# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv49.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv49.c`
**Purpose:** NV49 RAM probe wrapper. **Key symbols/config:** Type selection comes from `0x100914 & 3`, then `parts` is derived from `0x100200`. **Dependencies/integration:** Again reuses `nv40_ram_new_()`. **Risks/study notes:** Another example where the wrapper’s main job is adapting probe registers to shared reclocking code.
