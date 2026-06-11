# Research: sources/bpf-next/drivers/iio/adc/rn5t618-adc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/rn5t618-adc.c`
- ADC driver for the RICOH RN5T618 PMIC family. It supports single conversions, 4-sample averaged conversions, per-channel scale reporting, and publishes a small IIO mapping table for companion power drivers.
- Core control is via `RN5T618_ADCCNT3`: channel select, `AVG`, `GODONE`, and `AUTO`. `rn5t618_adc_read()` selects a channel, enables the end-of-conversion IRQ, starts a single conversion, waits on a completion, and reads a 12-bit result with `rn5t618_read_adc_reg()`.
- Channel scaling is encoded in `rn5t618_ratios[]`, which adjust the fixed 2.5 V reference for battery, adapter, USB, system, thermistor, and limit-monitor channels.
- Integration uses the parent `struct rn5t618`, regmap, regmap-IRQ translation (`regmap_irq_get_virq()`), threaded IRQ completion handling, and `devm_iio_map_array_register()` for consumer mappings.
- The driver explicitly disables any preexisting auto-conversion mode at probe before registering the IIO device.
- Risks/study notes: the provided macro `RN5T618_ADC_CHANNEL` ends with `.indexed = 1.` which is a visible syntax/initializer error in this snippet. Scale computation is purely formula-based with a fixed reference; no trim/calibration path is visible.
