# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.h`
- Purpose: pad object definition, pad ID namespace macros, pad-mode enum, backend function table, and public prototypes.
- Important symbols/config: `NVKM_I2C_PAD_HYBRID/CCB/EXT`, `enum nvkm_i2c_pad_mode`, `nvkm_i2c_pad_func`, backend constructor declarations, and `PAD_*` logging macros.
- Dependencies: `priv.h`.
- Integration role: shared type contract across pad, bus, AUX, and discovery code.
- Risks: ID namespace collisions would break lookup logic in `base.c`.
- Study notes: the separate ID spaces explain how BIOS CCB entries and external encoder pads coexist in one list.
