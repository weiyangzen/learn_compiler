# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv20.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv20.c`
**Purpose:** NV20 RAM probe path with partition count. **Key symbols/config:** Type is chosen from `0x001218` bits 8-9, size from `0x10020c`, and `(*pram)->parts` is set from `0x100200 & 3` plus one. **Dependencies/integration:** Uses `nv04_ram_func`, but the partition count later feeds comptag allocation in NV20+ FB code. **Risks/study notes:** Wrong `parts` value would distort compression-tag allocation.
