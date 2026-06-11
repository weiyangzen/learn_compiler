# Research: sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5.c`
- Qualcomm ADC5/ADC7 IIO driver for SPMI PMICs, with support for multiple hardware families through `adc5_data_pmic`, `adc7_data_pmic`, and `adc5_data_pmic_rev2`.
- Key state is `struct adc5_chip` plus per-channel `struct adc5_channel_prop`; DT parsing fills channel number, optional SID, decimation, prescale, settle time, averaging, calibration method, and label. The `reg` property is treated as a virtual channel for ADC7 (`sid << 8 | channel`).
- Conversion is split by hardware generation: `adc5_configure()` + `adc5_do_conversion()` for classic ADC5, and `adc7_configure()` + `adc7_do_conversion()` for ADC7. Both paths serialize access with `lock`, use completion-or-polling for EOC, then feed raw codes into `qcom_adc5_hw_scale()`.
- Channel metadata tables (`adc5_chans_pmic`, `adc7_chans_pmic`, `adc5_chans_rev2`) define IIO type, DT-visible datasheet names, default prescale indices, and hardware-calibrated scaling functions.
- Integration depends on parent regmap access plus helpers from `qcom-vadc-common` for prescaling, averaging, decimation, settle-time parsing, and hardware-code scaling.
- Risks/study notes: the conversion abstraction carries both `data_volt` and `data_cur`, but this file only ever reads voltage data and never uses `data_cur`, so current-specific paths look unfinished. `adc7_do_conversion()` ignores the return value from `wait_for_completion_timeout()` and only checks status afterward, which weakens timeout/error reporting compared with the ADC5 path.
