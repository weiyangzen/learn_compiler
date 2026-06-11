# Research: sources/bpf-next/drivers/thermal/amlogic_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/amlogic_thermal.c`
- Purpose: Amlogic G12/A1 thermal sensor driver with SoC-specific calibration constants and efuse-derived trim handling.
- Important symbols: calibration structs `amlogic_thermal_soc_calib_data` / `amlogic_thermal_data`, conversion routine `amlogic_thermal_code_to_millicelsius()`, `amlogic_thermal_initialize()/enable()/disable()`, DT match table for CPU/DDR variants.
- Dependencies/integration: depends on MMIO regmap, secure AO syscon for trim data, a clock, and the OF thermal framework; enables hwmon exposure via `devm_thermal_add_hwmon_sysfs()`.
- Risks/study notes: this driver only exposes temperature reads, not hardware trip programming or IRQ handling; calibration validity is mandatory and probe fails if efuse version bits do not indicate supported trim data; the temperature formula in the file header is the key study anchor.
