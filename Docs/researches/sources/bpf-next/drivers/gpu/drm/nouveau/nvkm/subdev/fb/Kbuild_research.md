# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/Kbuild

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/Kbuild`
**Purpose:** Build manifest for the FB/RAM subdev implementation set. **Key symbols/config:** Adds generation-specific FB backends (`nv04` through `gb202`), the RM/GSP wrapper `r535.o`, shared RAM manager code, and memory-type calculators (`sddr2`, `sddr3`, `gddr3`, `gddr5`) into `nvkm-y`. **Dependencies/integration:** This is the compilation switchboard that decides which source files participate in the Nouveau NVKM FB subsystem. **Risks/study notes:** Manifest order mirrors architecture layering and is a useful map for studying family evolution.
