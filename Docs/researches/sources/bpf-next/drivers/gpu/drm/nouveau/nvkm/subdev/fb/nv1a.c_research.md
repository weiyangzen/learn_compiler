# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv1a.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv1a.c`
**Purpose:** NV1A FB backend variant. **Key symbols/config:** Reuses the NV10 tile hooks and swaps in `nv1a_ram_new`. **Dependencies/integration:** Generic `nvkm_fb_new_()` wrapper. **Risks/study notes:** The only visible difference from NV10 here is RAM sourcing.
