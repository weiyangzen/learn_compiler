# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgm200.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgm200.c`
- Purpose: GM200 pad backends with GM200-specific mode registers and AUX backend.
- Important symbols/config: `gm200_i2c_pad_mode()`, shared/dedicated pad function tables, constructors.
- Dependencies: GF119 bus backend and GM200 AUX backend.
- Integration role: Maxwell-style pad switching layer used by the GM200 I2C frontend.
- Risks: like other pad backends, correctness depends on `pad->id` mapping directly to hardware pad index.
- Study notes: this file is the pad-side counterpart to `auxgm200.c`.
