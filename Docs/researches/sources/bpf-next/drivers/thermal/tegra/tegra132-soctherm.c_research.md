# Research: sources/bpf-next/drivers/thermal/tegra/tegra132-soctherm.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra132-soctherm.c`
- Purpose: Tegra132-specific soctherm tables, structurally very close to Tegra124.
- Important symbols/config: `tegra132_tsensor_config`, groups using `TEGRA124_SOCTHERM_SENSOR_*` IDs, mutable `static struct tegra_tsensor tegra132_tsensors[]`, `tegra132_soctherm_fuse`, exported `tegra132_soctherm` with `use_ccroc = true`.
- Dependencies: includes `tegra124-soctherm.h`, implying Tegra132 reuses Tegra124 sensor ID bindings.
- Integration role: provides calibration coefficients and fuse interpretation for the generic Tegra soctherm layer; `use_ccroc = true` is the notable behavioral knob vs 114/124.
- Risks: reuse of Tegra124 binding constants is efficient but easy to misread as a copy-paste artifact; most values differ only numerically, so regressions are likely table-entry mistakes rather than logic bugs.
- Study notes: the only obvious behavioral delta in the exported SoC descriptor is `use_ccroc`, so that flag is a key follow-up in the shared soctherm code.
