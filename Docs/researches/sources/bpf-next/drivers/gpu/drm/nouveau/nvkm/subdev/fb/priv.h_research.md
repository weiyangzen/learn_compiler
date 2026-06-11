# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/priv.h

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/priv.h`
**Purpose:** Private FB-subdev API contract. **Key symbols/config:** Declares `struct nvkm_fb_func` with lifecycle hooks, sysmem/vidmem/VPR sub-structs, tile callbacks, `ram_new`, `default_bigpage`, and optional thermal clock-gate pack; also prototypes every cross-file helper used in this directory, plus `r535_fb_new()`. **Dependencies/integration:** This header is the hub linking all FB and RAM family files. **Risks/study notes:** Understanding which fields are actually populated by a given generation is essential; many are optional.
