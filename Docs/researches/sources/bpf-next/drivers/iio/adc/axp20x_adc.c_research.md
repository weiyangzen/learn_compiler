# Research: sources/bpf-next/drivers/iio/adc/axp20x_adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/axp20x_adc.c`
Purpose: regmap-backed ADC driver for multiple X-Powers PMIC families (`AXP192`, `AXP20x`, `AXP22x`, `AXP717`, `AXP813`) exposing power, temperature, TS, GPIO, and battery measurements via IIO.

Important symbols/configuration:
- `struct axp_data` is the per-chip descriptor: `iio_info`, channel array, enable-register masks, ADC-rate function, and IIO consumer maps.
- Channel tables encode family-specific differences in channel numbering, address registers, and raw/scale/offset support.
- `axp*_adc_raw()`, `axp*_adc_scale()`, and `axp*_adc_offset()` provide family-specific conversion logic; AXP717 is notable for its shared `AXP717_ADC_DATA_H` muxed channel.
- Probe enables ADC blocks using `adc_en1` / `adc_en2` masks and sets a default rate of `100` via family-specific rate encoders when available.

Dependencies and integration:
- Depends on parent `axp20x_dev` MFD-provided `regmap`.
- Registers IIO consumer maps so other drivers like power-supply consumers can look up ADC channels by label.
- Uses `axp20x_read_variable_width()` and PMIC register constants from the MFD headers rather than direct MMIO.

Risks:
- Probe ignores return values from some `regmap_write()` / `adc_rate()` calls, so partial hardware-init failures could be silent.
- AXP717 per-read mux selection writes `AXP717_ADC_DATA_SEL` without serialization beyond the IIO read path; concurrent consumers would rely on IIO core serialization behavior.
- Several channels intentionally leave scale/offset undefined; userspace must not assume all voltage/current/temp channels are fully calibrated.
- Cleanup disables ADC blocks unconditionally, which is simple but could surprise other in-kernel users if the ADC block were ever shared outside this driver model.

Study notes:
- Best way to read this file is by family: data tables first, then raw/scale/offset functions, then common probe/remove.
- The IIO map arrays are important integration glue, especially for power-supply drivers.
