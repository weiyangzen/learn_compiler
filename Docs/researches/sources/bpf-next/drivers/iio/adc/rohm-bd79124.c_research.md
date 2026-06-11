# Research: sources/bpf-next/drivers/iio/adc/rohm-bd79124.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/rohm-bd79124.c`
- Purpose: IIO + GPIO driver for ROHM BD79124, exposing up to 8 ADC channels, threshold events, and unused pins as GPOs over I2C/regmap.
- Important symbols/config: `bd79124_data` caches threshold state, suppression state, GPIO validity mask, and conversion mutex. `bd79124_regmap` uses 16-bit register addresses with device-specific multi-read/write flags. Channel/limit packing is handled by `bd79124_raw`, `BD79124_RAW_TO_INT`, and `bd79124_{read,write}_reg_to_int()`.
- Dependencies/integration: built on `regmap`, IIO event ABI, threaded IRQs, regulators (`vdd`, `iovdd`), and gpiolib. Probe uses `devm_iio_adc_device_alloc_chaninfo_se()` so DT child channels decide which pins are ADCs vs GPOs.
- Risks: `bd79124_enable_event()` appears to use `alarm_f_limit` for both rising and falling cases, so rising re-enable/programming likely writes the wrong cached limit. Event handling depends on rate-limiting by temporarily widening thresholds; stale cache or failed restore can silently suppress alerts.
- Study notes: measurement control is sequencer-centric: raw reads temporarily replace `AUTO_CHANNELS`, perform a one-channel conversion, then restore the prior background monitoring set.
