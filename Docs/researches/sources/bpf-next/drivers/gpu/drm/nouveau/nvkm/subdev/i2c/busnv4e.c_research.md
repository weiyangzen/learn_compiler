# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv4e.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv4e.c`
- Purpose: NV4E-style MMIO I2C bus backend.
- Important symbols/config: drive/sense helpers on `0x600800 + drive`, `nv4e_i2c_bus_func`, and `nv4e_i2c_bus_new()`.
- Dependencies: generic bus core and bit-banged transfer logic.
- Integration role: transitional backend between VGA-based and later dedicated register-block I2C implementations.
- Risks: bit masks are magic and hardware-specific; constructor also ignores `nvkm_i2c_bus_ctor()` failure.
- Study notes: functionally close to `busgf119.c` but with different signal encoding.
