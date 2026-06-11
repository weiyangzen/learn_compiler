# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv50.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv50.c`
- Purpose: NV50-style MMIO I2C bus backend using a lookup table of per-bus register addresses.
- Important symbols/config: `addr[]` register map, cached `bus->data`, drive/sense/init helpers, and `nv50_i2c_bus_new()`.
- Dependencies: generic bus core and bit-banged transfer path.
- Integration role: used by several pad backends including G94 shared pads.
- Risks: address table bounds-check is explicit, but constructor again ignores `nvkm_i2c_bus_ctor()` return value; cached `bus->data` assumes exclusive ownership of the register.
- Study notes: unlike `busgf119`, this backend writes the whole cached register word, not masked bits.
