# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv04.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv04.c`
- Purpose: NV04 pad backend exposing only bus creation.
- Important symbols/config: `nv04_i2c_pad_func` and `nv04_i2c_pad_new()`.
- Dependencies: NV04 bus backend.
- Integration role: legacy pad constructor for the common I2C framework.
- Risks: no pad mode switching or AUX support exists here.
- Study notes: simplest possible pad backend.
