# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/base.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/base.c`
- Purpose: generic current/power-sensor discovery and reading subsystem using BIOS-described external INA sensors over I2C.
- Important symbols/config: sensor validation helpers, per-sensor read functions (`ina209`, `ina219`, `ina3221`), `nvkm_iccsense_read_all()`, sensor/rail creation, BIOS parsing in `nvkm_iccsense_oneinit()`, and sensor config writes in `init()`.
- Dependencies: BIOS extdev/ICCSENSE/power-budget tables, I2C bus lookup, and public `subdev/iccsense.h`.
- Integration role: builds a runtime list of sensors/rails and exposes aggregate power reading plus power-budget metadata.
- Risks: invalid sensor identity only marks `data_valid=false` and continues; configuration mismatches across rails on one sensor are only logged; rail readings return raw computed values without visible unit annotation in this file.
- Study notes: the subsystem is data-driven from BIOS tables; understanding BIOS entries is as important as the code.
