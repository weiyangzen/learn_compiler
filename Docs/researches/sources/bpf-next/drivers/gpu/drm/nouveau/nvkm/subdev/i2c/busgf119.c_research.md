# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busgf119.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busgf119.c`
- Purpose: GF119 native I2C bus backend.
- Important symbols/config: register-backed SCL/SDA drive/sense helpers, `gf119_i2c_bus_init()`, `gf119_i2c_bus_func`, and `gf119_i2c_bus_new()`.
- Dependencies: MMIO at `0x00d014 + drive*0x20`, generic bus core, and `nvkm_i2c_bit_xfer()`.
- Integration role: provides pad-attached per-bus line control for Fermi/Kepler-era hybrid pads using the generic bit-banged transfer algorithm.
- Risks: constructor ignores return from `nvkm_i2c_bus_ctor()`; if adapter registration fails, the object still appears initialized.
- Study notes: nearly all actual protocol logic is delegated to `bit.c`; this file is pure GPIO/MMIO plumbing.
