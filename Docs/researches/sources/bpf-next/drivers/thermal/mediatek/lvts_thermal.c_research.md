# Research: sources/bpf-next/drivers/thermal/mediatek/lvts_thermal.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/mediatek/lvts_thermal.c`
- Purpose: MediaTek LVTS thermal driver for multiple SoC families. It builds a domain of LVTS controllers/sensors, reads calibration from NVMEM, converts raw values to temperatures, registers thermal zones, and wires IRQ-driven trip handling.
- Important symbols/configuration: register macros for the LVTS block; `lvts_data`/`lvts_ctrl_data`/`lvts_sensor_data` as the main SoC description tables; measurement modes `LVTS_MSR_IMMEDIATE_MODE`, `LVTS_MSR_FILTERED_MODE`, `LVTS_MSR_ATP_MODE`; platform conversion hooks in `lvts_platform_ops`; per-compatible `of_device_id` entries and large per-SoC calibration-offset maps.
- Dependencies/integration: Linux thermal framework (`devm_thermal_of_zone_register`, `thermal_zone_device_update`), NVMEM cells for efuse data, clocks/resets/IRQs/platform resources, DT sensor IDs from `dt-bindings/thermal/mediatek,lvts-thermal.h`, optional debugfs register dumps, and hwmon sysfs export.
- Risks/study notes: several visible sharp edges deserve scrutiny: `mt7987_lvts_ap_data` does not set `.ops`, but `lvts_raw_to_temp()`/`lvts_temp_to_raw()` unconditionally dereference them; `gt_calib_bit_offset = 32` is used with `(((u32 *)calib)[0] >> offset)`, which is invalid for a 32-bit shift; `lvts_ctrl_configure()` computes `LVTS_CALSCALE_CONF` but never writes `LVTS_CALSCALE`; `golden_temp` and `golden_temp_offset` are global, so multiple LVTS instances could share mutable calibration state unexpectedly.
