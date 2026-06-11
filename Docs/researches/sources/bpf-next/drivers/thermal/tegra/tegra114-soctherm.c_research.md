# Research: sources/bpf-next/drivers/thermal/tegra/tegra114-soctherm.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra114-soctherm.c`
- Purpose: static SoC description for Tegra114 soctherm; no probe logic, only sensor/group/fuse constants exported as `tegra114_soctherm`.
- Important symbols/config: register bit masks for thermtrip and level0 thresholds, `tegra114_tsensor_config`, four `tegra_tsensor_group` descriptors, eight `tegra_tsensors[]`, `tegra114_soctherm_fuse`, `const struct tegra_soctherm_soc tegra114_soctherm`.
- Dependencies: `dt-bindings/thermal/tegra114-soctherm.h` for group IDs and local `"soctherm.h"` for structure layouts/register macros.
- Integration role: feeds a generic Tegra soctherm driver with sensor topology, calibration fuse layout, threshold grain (`1000` mC), and bits-per-threshold (`8`).
- Risks: all calibration coefficients and fuse offsets are hard-coded magic values; GPU and MEM share the same thermtrip threshold mask, so mistakes in shared register semantics would be hard to spot here.
- Study notes: compare with Tegra124/132/210 to see how only data tables change while the generic driver can stay stable.
