# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv44.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv44.c`
**Purpose:** NV44 RAM probe wrapper. **Key symbols/config:** Same type selection from `0x100474` as NV41, but does not set `parts` after `nv40_ram_new_()`. **Dependencies/integration:** Shares NV40 reclocking machinery. **Risks/study notes:** Missing explicit `parts` setup is notable relative to NV41/NV49.
