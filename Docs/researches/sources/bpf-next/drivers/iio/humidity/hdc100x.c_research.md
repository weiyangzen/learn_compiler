# Research: sources/bpf-next/drivers/iio/humidity/hdc100x.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hdc100x.c`
Purpose: buffered/direct I2C driver for TI HDC100x temperature/humidity sensors with configurable integration time and heater control. Important symbols: `hdc100x_data`, integration-time tables, `hdc100x_update_config()`, `hdc100x_get_measurement()`, heater status/write handling, and buffer ops toggling `ACQ_MODE`. Dependencies: SMBus word-swapped writes plus raw I2C reads, IIO triggered buffer, mutex + direct-mode claims, and sysfs constants advertising available integration times/heater values. Integration role: one-shot reads trigger a single conversion per channel; buffered mode switches the chip into combined acquisition and reads both channels in the trigger handler. Risks/study notes: probe seeds config by calling setters without checking their return values; timing depends on cached `adc_int_us`; the trigger handler assumes a 4-byte dual-read starting at temperature register in acquisition mode.
