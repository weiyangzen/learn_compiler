# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramfuc.h

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramfuc.h`
**Purpose:** Inline helper layer for building RAM transition scripts via `nvkm_memx`. **Key symbols/config:** `struct ramfuc` carries current `memx` program state; `struct ramfuc_reg` describes cached/strided register targets; helpers like `ramfuc_mask()`, `ramfuc_wait()`, `ramfuc_train()`, and the `ram_*` macros form the DSL used in reclocking backends. **Dependencies/integration:** Consumed heavily by GF100/GK104/GT215 RAM code. **Risks/study notes:** Sequence caching means reads may return staged values rather than hardware values within a transaction; that is intentional and important when reasoning about scripts.
