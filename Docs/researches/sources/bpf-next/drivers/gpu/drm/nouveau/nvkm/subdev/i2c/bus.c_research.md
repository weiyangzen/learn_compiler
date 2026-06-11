# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.c`
- Purpose: generic NVKM I2C bus framework and Linux `i2c_adapter` integration for both hardware and software buses.
- Important symbols/config: pre/post transfer hooks, Linux algo wrappers, `nvkm_i2c_bus_init()/fini()/acquire()/release()/probe()`, constructor/destructor, and `NvI2C` option handling.
- Dependencies: pad arbitration, Linux I2C core, optional `i2c-algo-bit`, and bus backend callbacks.
- Integration role: normalizes bus locking and adapter registration across all GPU generations and external bridges.
- Risks: acquisition relies on pad-mode state shared with AUX; the `NvI2C` option toggles between internal bit-banging and backend `.xfer`, so config changes can alter timing/behavior substantially.
- Study notes: `nvkm_i2c_bus_probe()` temporarily mutates `udelay` for probing, which can affect fragile devices.
