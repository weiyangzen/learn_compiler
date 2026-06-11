# Research: sources/bpf-next/drivers/thermal/tegra/tegra210-soctherm.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra210-soctherm.c`
- Purpose: Tegra210 soctherm data tables with 9-bit threshold fields and explicit thermtrip storage.
- Important symbols/config: wider thermtrip masks (`0x1ff` fields), `TEGRA210_THRESH_GRAIN = 500`, `TEGRA210_BPTT = 9`, `tegra210_soctherm_fuse`, `tegra210_tsensor_thermtrips[]`, exported `tegra210_soctherm`.
- Dependencies: local `"soctherm.h"`, Tegra fuse interface, and Tegra124 dt-binding IDs reused for sensor groups.
- Integration role: configures the shared Tegra soctherm driver for Tegra210’s wider threshold encoding, different fuse bit layout, and per-group thermtrip bookkeeping through `.thermtrips`.
- Risks: `tegra210_tsensor_thermtrips[]` is initialized only with sentinel `.id = TEGRA124_SOCTHERM_SENSOR_NUM`, so the generic driver must populate/interpret it correctly; threshold grain change from 1000 to 500 affects all conversions.
- Study notes: this file shows the main hardware-generation jump in the subset: wider thresholds plus explicit thermtrip state, not a new driver architecture.
