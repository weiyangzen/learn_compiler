# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgf119.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgf119.c`
- Purpose: GF119-era AUX backend definition reusing g94 transfer logic but enabling address-only transactions.
- Important symbols/config: `gf119_i2c_aux` function table and `gf119_i2c_aux_new()`.
- Dependencies: `g94_i2c_aux_new_()` and `g94_i2c_aux_xfer()`.
- Integration role: thin policy variant for newer hardware semantics atop the same transaction engine.
- Risks: behavior differences are encoded only through `.address_only = true`; any deeper hardware divergence would be invisible here.
- Study notes: this is a minimal example of how the backend API abstracts only the necessary deltas.
