# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp100.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp100.c`
**Purpose:** GP100 RAM backend with simpler init and different FBPA probing. **Key symbols/config:** `gp100_ram_init()` reruns RAM-map scripts using register block `0x9a065c/...`; `gp100_ram_probe_fbpa()` reads `0x90020c + fbpa*0x4000`; backend func only provides probing and init, not reclocking callbacks. **Dependencies/integration:** Uses `gf100_ram_ctor()` for VRAM sizing/MM layout. **Risks/study notes:** Compared with GK104/GF100, this backend is much thinner and appears not to support software reclocking in this subset.
