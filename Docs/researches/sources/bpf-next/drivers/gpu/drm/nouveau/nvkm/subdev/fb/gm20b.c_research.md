# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm20b.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm20b.c`
**Purpose:** GM20B integrated variant of the GM200-style FB backend. **Key symbols/config:** Uses `gm200_fb_init` and `gm200_fb_init_page`, but omits any `ram_new` hook because VRAM allocation is not supported. **Dependencies/integration:** Still constructed through `gf100_fb_new_()`. **Risks/study notes:** Like GK20A, the absence of dedicated RAM management is the important difference.
