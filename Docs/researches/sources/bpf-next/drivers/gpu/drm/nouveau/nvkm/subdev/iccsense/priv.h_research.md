# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/priv.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/priv.h`
- Purpose: private ICC sense types and constructors.
- Important symbols/config: `nvkm_iccsense_sensor`, `nvkm_iccsense_rail`, `nvkm_iccsense_ctor()`, `nvkm_iccsense_new_()`.
- Dependencies: public `subdev/iccsense.h` and BIOS extdev type enum.
- Integration role: shared internal model for the generic ICC sense implementation.
- Risks: rail `mohm` is only `u8`, so resistor values above 255 mΩ cannot be represented directly here.
- Study notes: sensor objects own the I2C adapter/address/config; rail objects attach conversion logic.
