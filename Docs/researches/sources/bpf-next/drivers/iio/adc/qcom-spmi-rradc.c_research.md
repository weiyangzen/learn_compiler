# Research: sources/bpf-next/drivers/iio/adc/qcom-spmi-rradc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-rradc.c`
- Round-robin ADC driver for PMI8998/PM660 PMICs, exposing a fixed set of dedicated channels such as battery ID, battery therm, skin temp, USB/DC voltage/current, die temp, charger temp, and GPIO voltage.
- Channel behavior is table-driven through `struct rradc_channel`: each entry provides register offsets, readiness/status registers, optional trigger info, and an optional `scale_fn` for channels that need custom processed output (`rradc_post_process_batt_id()`).
- Sampling is mostly “read already-running state” rather than per-request conversion setup. `rradc_do_conversion()` optionally triggers continuous mode for channels that need it (`USBIN_V`, `DIE_TEMP`, `BATT_ID`), waits for readiness, performs a coherent double-read via `rradc_read()`, and postselects the active battery-ID current range.
- Scale/offset reporting is implemented through IIO `read_raw` with custom logic in `rradc_read_scale()` and `rradc_read_offset()`. Charger-temperature coefficients depend on PMIC subtype and fab ID via `qcom_pmic_get()` and `rradc_get_fab_coeff()`.
- Integration depends on parent regmap access and PMIC identification from `soc/qcom/qcom-spmi-pmic.h`; there is no IRQ/completion path because the hardware maintains rolling measurements.
- Risks/study notes: the processed-read branch is visibly wrong: `*val = chan->scale_fn(chip, adc_code, val);` stores the helper’s return code (typically `0`) into the output and discards the computed processed value written through `val`. Channel readiness failures intentionally surface as `-ENODATA`, so absent external inputs are treated as unavailable rather than zero.
