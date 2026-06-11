# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf108.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf108.c`
**Purpose:** GF108 RAM backend specialization. **Key symbols/config:** `gf108_ram_probe_fbp_amount()` changes how per-FBP capacity is summed across FBPAs, then reuses GF100 init/calc/prog/tidy paths via a different `nvkm_ram_func`. **Dependencies/integration:** Constructed with `gf100_ram_new_()`. **Risks/study notes:** Only capacity probing changes, but that directly affects total VRAM and MM heap layout.
