# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp102.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp102.c`
**Purpose:** GP102 RAM constructor using already-known vidmem size. **Key symbols/config:** `gp102_ram_new()` gets RAM type from BIOS memtype, size from `fb->func->vidmem.size(fb)`, constructs a minimal `nvkm_ram`, then rebuilds the VRAM MM heap excluding VGA/VBIOS reserved regions. **Dependencies/integration:** Reuses `gp100_ram_init` but not the older probe logic. **Risks/study notes:** This path assumes `vidmem.size` is accurate; if size probing is wrong, the allocator will be wrong too.
