# Research: sources/bpf-next/drivers/iio/adc/ti-ads1100.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads1100.c`
- Purpose: I2C IIO driver for ADS1100/ADS1000 single-channel ADCs with runtime-PM-managed continuous mode, configurable gain, and optional data-rate selection.
- Important symbols/configuration: one-byte config register fields `SC`, `DR`, and `PGA`; `ads1100_setup()` probes capability by writing continuous mode and reading back DR bits; `supports_data_rate` distinguishes ADS1100 from ADS1000; `ads1100_get_adc_result()` left-shifts samples to normalize varying effective resolution.
- Dependencies: I2C, `vdd` regulator, runtime PM autosuspend, mutex-protected direct reads.
- Integration role: simple single-channel driver that keeps a cached config byte and powers the analog rail down during runtime suspend.
- Risks: scale-setting math depends on current regulator voltage and integer rounding; runtime resume assumes rewriting the mode bit is enough to restore config after power loss; `read_raw` uses `chan->address` even though the static channel does not explicitly set one, so it relies on zero initialization.
- Study notes: the interesting part is the capability probe in `ads1100_setup()` and the normalization of lower-resolution modes into a signed 16-bit result space.
