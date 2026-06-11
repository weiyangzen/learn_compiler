# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf100.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf100.c`
**Purpose:** GF100-family RAM discovery, training preparation, and memclk transition scripting. **Key symbols/config:** `gf100_ram_calc()` parses BIOS rammap/ramcfg/timing entries, computes PLL coefficients, stages a long `ramfuc` script, and branches between mode 0/1 flows; `gf100_ram_init()` loads GDDR5 training patterns; `gf100_ram_ctor()` probes FBP/LTC layout and creates one or two VRAM MM regions for mixed-memory boards. **Dependencies/integration:** Uses BIOS PLL/timing tables, clock sources, memx scripting, MM allocators, and the generic GDDR helpers. **Risks/study notes:** This file contains dense magic-register programming and several “XXX” comments; mixed-memory handling plus training state makes it one of the highest-risk pieces in the subset.
