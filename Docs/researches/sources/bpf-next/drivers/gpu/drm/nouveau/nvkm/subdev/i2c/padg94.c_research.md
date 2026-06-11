# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padg94.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padg94.c`
- Purpose: G94 pad backends for shared and dedicated pads, including explicit mode switching between native I2C and AUX.
- Important symbols/config: `g94_i2c_pad_mode()`, `g94_i2c_pad_s_func`, `g94_i2c_pad_x_func`, and corresponding constructors.
- Dependencies: G94 AUX backend and NV50 bus backend.
- Integration role: defines how hybrid hardware pads are programmed when claimed by I2C or AUX.
- Risks: register programming is mode-sensitive and uses hard-coded per-pad spacing; wrong `id` base would point at wrong registers.
- Study notes: shared (`_s_`) pads expose a `.mode()` callback, dedicated (`_x_`) pads do not.
