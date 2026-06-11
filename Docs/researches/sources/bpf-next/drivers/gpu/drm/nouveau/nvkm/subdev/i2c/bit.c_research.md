# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bit.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bit.c`
- Purpose: software bit-banged I2C algorithm used when direct GPIO-style pad control is available.
- Important symbols/config: timing constants, `i2c_start()/stop()`, bit read/write helpers, byte get/put helpers, and exported `nvkm_i2c_bit_xfer()`.
- Dependencies: only compiled functionally under `CONFIG_NOUVEAU_I2C_INTERNAL`; otherwise returns `-ENODEV`.
- Integration role: backend for buses whose `nvkm_i2c_bus_func` provides `drive_*` and `sense_*` callbacks, and for the Linux `i2c-algo-bit` path in `bus.c`.
- Risks: timing is fixed and conservative; bus lockup recovery is limited; correctness depends on physical lines actually reflecting `sense_*` state.
- Study notes: there are two software-I2C layers in this subsystem: this internal implementation and Linux `i2c-algo-bit` integration in `bus.c`.
