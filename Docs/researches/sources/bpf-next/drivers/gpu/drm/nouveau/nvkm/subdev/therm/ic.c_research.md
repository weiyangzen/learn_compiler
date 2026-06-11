# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/ic.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/ic.c`
- Purpose: probes external I2C monitoring chips and attaches one to the thermal subsystem.
- Important symbols/deps: `probe_monitoring_device()`, static `nv_board_infos[]`, `nvkm_therm_ic_ctor()`; depends on BIOS extdev tables, I2C bus probing, and Linux hwmon client detection.
- Integration/risk/study notes: tries BIOS-declared devices first, then a static heuristic list unless probing is skipped. External monitor presence augments thermal data but is inherently platform-specific and probe-order-sensitive.
