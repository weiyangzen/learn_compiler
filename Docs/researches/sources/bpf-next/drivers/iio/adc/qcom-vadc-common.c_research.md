# Research: sources/bpf-next/drivers/iio/adc/qcom-vadc-common.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-vadc-common.c`
- Shared conversion-math and DT-helper library for Qualcomm ADC families. It centralizes lookup tables, interpolation, calibration-graph math, ADC5 full-scale-code math, and exported helpers used by multiple drivers in this group.
- Important symbols are the thermistor/die-temp tables (`adcmap_100k_104ef_104fb*`, `adcmap7_die_temp`, `adcmap7_100k`), the legacy graph-based scaling entrypoint `qcom_vadc_scale()`, and the newer hardware-calibrated ADC5 entrypoint `qcom_adc5_hw_scale()`.
- The file cleanly separates two scaling models: older VADC/XOADC drivers use measured line graphs (`struct vadc_linear_graph`) plus `qcom_vadc_scale_*()`, while ADC5/ADC7 drivers use family-specific full-scale-code calculations and `scale_adc5_fn[]`.
- It also exports DT parsing helpers for prescaling, hardware settle time, averaging, and decimation (`qcom_adc5_prescaling_from_dt()`, `qcom_adc5_hw_settle_time_from_dt()`, `qcom_adc5_avg_samples_from_dt()`, `qcom_adc5_decimation_from_dt()`, `qcom_vadc_decimation_from_dt()`), plus temperature-to-threshold helpers for ADC_TM use.
- Integration role: this is the shared ABI/behavior layer that keeps per-driver files small and consistent; mistakes here affect many Qualcomm ADC drivers at once.
- Risks/study notes: `qcom_vadc_scale_code_voltage_factor()` clamps codes above `VADC5_MAX_CODE` to zero, which hides out-of-range/underflow-like conditions behind plausible low readings. Correct scale-function selection is critical because the same raw code can be mapped through very different thermistor or voltage models.
