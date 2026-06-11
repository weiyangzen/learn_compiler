# Research: sources/bpf-next/drivers/thermal/tegra/soctherm-fuse.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/tegra/soctherm-fuse.c`
- Purpose/integration: Computes SOCTHERM calibration coefficients from Tegra fuse registers and shared tsensor calibration state, producing packed `THERMA/THERMB` values for `SENSOR_CONFIG2`.
- Key points/risks/study: Important symbols are `div64_s64_precise()`, `tegra_calc_shared_calib()`, and `tegra_calc_tsensor_calib()`; the code handles different fuse layouts through `tegra_soctherm_fuse` metadata and applies per-sensor alpha/beta corrections. Risk: `tegra_calc_shared_calib()` appears to sign-extend `val` rather than extracted `shifted_cp`, which deserves scrutiny because it can corrupt shared CP calibration.
