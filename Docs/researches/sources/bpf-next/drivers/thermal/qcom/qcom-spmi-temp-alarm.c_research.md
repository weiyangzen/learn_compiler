# Research: sources/bpf-next/drivers/thermal/qcom/qcom-spmi-temp-alarm.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/qcom-spmi-temp-alarm.c`
- Purpose: Qualcomm SPMI PMIC die-temperature alarm driver supporting GEN1, GEN2 revision variants, and TEMP_ALARM_LITE, with optional ADC-backed real temperature reads.
- Important symbols/configuration: `spmi_temp_alarm_data` dispatch table; stage/threshold lookup tables (`temp_map_gen1`, `temp_map_gen2_v1`, `temp_lite_*`); `qpnp_tm_chip`; critical-trip programming via `qpnp_tm_update_critical_trip_temp()`; revision-specific ops for TEMP_DAC and TEMP_LITE.
- Dependencies/integration: uses regmap access to PMIC alarm registers, optional IIO channel `"thermal"`, Linux thermal trip iteration APIs, threaded IRQs, and hwmon sysfs.
- Risks/study notes: without ADC, reported temperature is inferred from current alarm stage and hysteresis, not measured continuously; requested trip temperatures are quantized to hardware tables or TEMP_DAC steps; TEMP_LITE’s middle trip is software-only, so only warning and shutdown are backed by registers.
