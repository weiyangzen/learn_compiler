# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk20a.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk20a.c`
**Purpose:** GK20A integrated-GPU FB wrapper. **Key symbols/config:** Comment explicitly notes it is GF100-like “without the ability to allocate VRAM”; accordingly there is no `ram_new` hook or flush-page setup. **Dependencies/integration:** Still uses `gf100_fb_new_()` for common lifecycle. **Risks/study notes:** Missing VRAM allocator is the primary behavioral distinction to remember.
