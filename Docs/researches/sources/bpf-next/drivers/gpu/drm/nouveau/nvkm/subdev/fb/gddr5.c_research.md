# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr5.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr5.c`
**Purpose:** Helper for computing GDDR5 mode-register programming. **Key symbols/config:** `nvkm_gddr5_calc()` consumes BIOS `ramcfg_ver == 0x11` and `timing_ver == 0x20`, rewrites MR0/MR1/MR3/MR5/MR6/MR7/MR8, and tracks `mr1_nuts` for mixed-partition hardware behavior. **Dependencies/integration:** Used by GK104-family RAM transition scripts. **Risks/study notes:** The `NOTE00()` macro forces a branch the authors themselves call uncertain; several comments document “matches binary driver for now” rather than fully understood semantics.
