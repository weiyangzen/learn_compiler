# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv10.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv10.c`
**Purpose:** NV10 RAM probe path. **Key symbols/config:** Gets size from `0x10020c & 0xff000000` and type from bit 0 of `0x100200` (DDR1 vs SDRAM). **Dependencies/integration:** Reuses the inert `nv04_ram_func`. **Risks/study notes:** Straight probe-only backend with no runtime behavior beyond sizing/type.
