# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgf119.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgf119.c`
- Purpose: GF119 pad backends, structurally mirroring G94 but using GF119 bus/AUX implementations.
- Important symbols/config: shared and dedicated pad function tables plus constructors.
- Dependencies: `g94_i2c_pad_mode()`, `gf119_i2c_bus_new()`, `gf119_i2c_aux_new()`.
- Integration role: hardware-generation swap-in for pad-attached bus/AUX implementations.
- Risks: shared reuse of G94 mode programming assumes compatible pad control registers for that operation.
- Study notes: only transport backends differ; mode logic is inherited.
