# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/therm.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/therm.c`
Purpose: parses BIOS thermal tables for sensor calibration and fan policies. Important symbols: `therm_table()`, `nvbios_therm_sensor_parse()`, `nvbios_therm_fan_parse()`; recognizes tagged entry types for thresholds, slope/offset calibration, trip points, linear fan range, etc. Dependencies/integration: BIT `'P'` and thermal management code consuming `struct nvbios_therm_sensor` / `struct nvbios_therm_fan`. Risks/study: parser is tag-driven and only supports the core domain; behavior on unknown tags is silent.
