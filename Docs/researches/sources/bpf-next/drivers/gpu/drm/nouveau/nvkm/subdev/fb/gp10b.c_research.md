# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gp10b.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gp10b.c`
**Purpose:** GP10B FB wrapper. **Key symbols/config:** Uses GM200 init/page logic and GF100 interrupt/flush setup, but provides no RAM backend or special hooks. **Dependencies/integration:** Constructed by `gf100_fb_new_()`. **Risks/study notes:** Another integrated/simple variant whose meaning is mostly in what it omits.
