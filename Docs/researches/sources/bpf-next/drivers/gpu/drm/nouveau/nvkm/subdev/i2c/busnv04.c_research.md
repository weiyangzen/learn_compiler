# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv04.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv04.c`
- Purpose: NV04-era VGA-register-based I2C bus backend.
- Important symbols/config: drive/sense functions using VGA CRTC register access, `nv04_i2c_bus_func`, and `nv04_i2c_bus_new()`.
- Dependencies: `subdev/vga.h`, generic bus core, and bit-banged transfers.
- Integration role: oldest-style I2C implementation for legacy chips.
- Risks: uses separate drive and sense register indices from BIOS; bad BIOS data can miswire the bus.
- Study notes: this backend shows why the bus API separates drive/sense parameters.
