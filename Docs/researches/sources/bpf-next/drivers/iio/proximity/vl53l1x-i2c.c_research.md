# Research: sources/bpf-next/drivers/iio/proximity/vl53l1x-i2c.c

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/proximity/vl53l1x-i2c.c`
- Purpose: newer ST VL53L1X I2C ToF driver built around regmap, continuous autonomous ranging, IRQ/completion support, and a boot-time configuration blob.
- Important symbols/config: 16-bit register addresses, `vl53l1x_default_config[]` blob from ST’s Ultra Lite Driver, distance mode tables (`short`/`long`), timing-budget lookup tables, oscillator-calibrated inter-measurement programming, and `VL53L1X_RANGE_STATUS_VALID`.
- Dependencies/integration: uses `regmap`, regulator enable, optional reset-controller deassert, optional IRQ plus IIO trigger/buffer; direct reads and buffered reads both consume the same always-running autonomous mode started in `probe()`.
- Risks/study notes: the driver intentionally leaves ranging active for the lifetime of the device, so power/runtime implications depend on system policy; mode/timing budget values are opaque precomputed constants sourced from ST reference code; model ID mismatch is non-fatal; IRQ and polled paths both depend on `gpio_polarity` learned after the config blob is written.
