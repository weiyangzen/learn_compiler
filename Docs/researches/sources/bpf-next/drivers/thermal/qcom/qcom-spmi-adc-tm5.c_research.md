# Research: sources/bpf-next/drivers/thermal/qcom/qcom-spmi-adc-tm5.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/qcom-spmi-adc-tm5.c`
- Purpose: Qualcomm PMIC ADC thermal-monitor driver for TM5, TM-HC, and Gen2 blocks, exposing per-channel thermal zones whose trips are implemented as ADC-threshold comparisons.
- Important symbols/configuration: `adc_tm5_data` dispatch table; `adc_tm5_channel` and `adc_tm5_chip`; Gen1/Gen2 register layouts; per-generation `configure`, `disable_channel`, `isr`, and `init` hooks; DT child parsing in `adc_tm5_get_dt_channel_data()`.
- Dependencies/integration: uses parent `regmap`, IIO channels for current-temperature reads, Qualcomm VADC helper conversions (`qcom_adc_tm5_temp_volt_scale`, `qcom_adc5_*_from_dt`), threaded IRQs, thermal zones, and hwmon sysfs.
- Risks/study notes: Gen2 uses a shared configuration register bank and correctly serializes access with `adc_mutex_lock`; trip polarity is inverted in code because “high temperature” corresponds to a lower thermistor voltage; DT validation is present for channel IDs, prescaling, hw-settle, decimation, and averaging, but there is no visible duplicate-channel detection across child nodes.
