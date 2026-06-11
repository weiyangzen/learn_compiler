# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv04.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv04.c`
**Purpose:** Oldest RAM probe path. **Key symbols/config:** Reads `NV04_PFB_BOOT_0` to infer memory size and whether memory is SGRAM or SDRAM, then constructs a plain `nvkm_ram` with `nv04_ram_func`. **Dependencies/integration:** Used by several early FB backends. **Risks/study notes:** Size decode is branchy and tied to legacy boot-register encodings.
