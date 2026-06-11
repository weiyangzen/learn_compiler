# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/base.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/base.c`
- Purpose: core I2C subdevice implementation: discovery, pad/bus/AUX object graph creation from BIOS/DCB, interrupt handling, init/fini, and external encoder hookup.
- Important symbols/config: `nvkm_i2c_bus_find()/aux_find()`, `nvkm_i2c_intr_*`, `nvkm_i2c_new_()`, the `nvkm_i2c` subdev vtable, and external-driver table `nvkm_i2c_drv[]`.
- Dependencies: BIOS/DCB parsing, pad/bus/aux constructors, NVKM event framework, and Linux list management.
- Integration role: orchestrator that builds the runtime I2C topology and exposes per-connector buses/AUX channels to the rest of Nouveau.
- Risks: constructor failures are often logged and skipped rather than fatal, so runtime topology can be partially degraded; DCB type handling is table-driven and easy to miss for new hardware.
- Study notes: the second discovery pass handles external encoders separately from native buses, which is important for ANX9805 support.
