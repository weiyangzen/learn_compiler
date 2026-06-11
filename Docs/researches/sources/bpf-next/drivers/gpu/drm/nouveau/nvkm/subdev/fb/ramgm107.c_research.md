# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm107.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm107.c`
**Purpose:** GM107 RAM backend specialization. **Key symbols/config:** Changes FBP disable probing to use register `0x021c14`, keeps `upper = 0x1000000000ULL`, and otherwise reuses GK104 init/calc/prog/tidy with `gk104_ram_dtor`. **Dependencies/integration:** Constructed via `gk104_ram_new_()`. **Risks/study notes:** Address-space sizing and disable-mask source are the only visible deltas.
