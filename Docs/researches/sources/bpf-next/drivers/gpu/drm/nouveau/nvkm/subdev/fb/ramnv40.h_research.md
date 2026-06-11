# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.h

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.h`
**Purpose:** Private header for the NV40 RAM reclocking backend. **Key symbols/config:** Defines `struct nv40_ram` with cached `ctrl` and `coef` PLL programming values and declares `nv40_ram_new_()`. **Dependencies/integration:** Used by the NV40/NV41/NV44/NV49 probe wrappers. **Risks/study notes:** Small header; main interest is that later wrappers all share one reclocking implementation.
