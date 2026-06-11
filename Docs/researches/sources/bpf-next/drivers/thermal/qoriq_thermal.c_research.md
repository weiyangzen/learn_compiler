# Research: sources/bpf-next/drivers/thermal/qoriq_thermal.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qoriq_thermal.c`
- Purpose: NXP/Freescale QorIQ TMU driver covering TMU v1 and v2, using DT-provided calibration/range tables and polling-based temperature reads.
- Important symbols/configuration: TMU register map and access tables; `qoriq_tmu_data`; `tmu_get_temp()` with version-specific Celsius vs Kelvin interpretation; calibration loader `qoriq_tmu_calibration()`; monitoring enable in `qoriq_tmu_register_tmu_zone()`.
- Dependencies/integration: regmap MMIO with endian selection from DT `little-endian`, optional clock, DT properties `fsl,tmu-range` and `fsl,tmu-calibration`, thermal zones per site, and hwmon sysfs.
- Risks/study notes: no interrupt path is visible, so temperature acquisition is polling-only; v2 readings may include 0.5 K increments via `TRITSR_TP5`; several macros are duplicated in-file, which is harmless to compilation but makes the register block harder to audit.
