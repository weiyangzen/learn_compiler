# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgk104.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgk104.c`
**Purpose:** GK104-family RAM backend with extensive BIOS-driven transition logic for GDDR5 and DDR3. **Key symbols/config:** Maintains a parsed list of `nvkm_ram_data` configs, detects per-partition “nuts” differences, computes PLLs including a special hi-clock path, stages large `ramfuc` scripts in `gk104_ram_calc_gddr5()`/`gk104_ram_calc_sddr3()`, and initializes link-training data from BIOS `M0205/M0209` tables. **Dependencies/integration:** Builds on GF100 probe/ctor logic, BIOS RAM/timing/training tables, GPIO voltage controls, memx, and GDDR5/SDDR3 MR calculators. **Risks/study notes:** This is another major complexity center: transition sequencing depends on dozens of BIOS bits and per-partition overrides, and the code explicitly treats some fields as “don’t touch if invariant.”
