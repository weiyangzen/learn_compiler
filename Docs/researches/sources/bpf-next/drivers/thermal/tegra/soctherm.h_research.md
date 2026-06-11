# Research: sources/bpf-next/drivers/thermal/tegra/soctherm.h

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/tegra/soctherm.h`
- Purpose/integration: Internal header defining SOCTHERM register masks, sensor/group/fuse metadata structures, calibration interfaces, and extern SoC descriptor declarations used by common and per-SoC Tegra code.
- Key points/risks/study: The most important contracts are `tegra_tsensor_group`, `tegra_tsensor`, `tegra_soctherm_fuse`, and `tegra_soctherm_soc`; they describe how common code locates temps, thresholds, thermtrip masks, and fuse layouts. Study note: many register bit meanings are intentionally deferred to per-SoC source files via masks/offsets stored in these structs.
