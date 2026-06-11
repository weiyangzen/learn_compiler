# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.h

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.h`
**Purpose:** Private declarations for RAM backends and MR calculators. **Key symbols/config:** Prototypes generic ctor/init/del helpers, per-generation RAM constructors, FBP/FBPA probe helpers, and memory-type-specific calculators like `nvkm_gddr3_calc()`/`nvkm_gddr5_calc()`. **Dependencies/integration:** This is the shared interface surface for all `ram*.c` files. **Risks/study notes:** Header shows the architecture clearly: probe/construct/init/calc/prog/tidy are the standard backend phases.
