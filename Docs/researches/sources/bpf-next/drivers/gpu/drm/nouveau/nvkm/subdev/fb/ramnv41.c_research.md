# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv41.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv41.c`
**Purpose:** NV41 RAM probe wrapper. **Key symbols/config:** Selects RAM type from `0x100474` bits and sets `parts` from `0x100200`, then reuses `nv40_ram_new_()`. **Dependencies/integration:** Thin front-end over the NV40 reclocking backend. **Risks/study notes:** Probe logic differs from NV40 only in source register selection.
