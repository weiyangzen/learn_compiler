# Research: sources/bpf-next/drivers/iio/chemical/ams-iaq-core.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/ams-iaq-core.c`
Direct-mode I2C driver for AMS iAQ-Core VOC sensors exposing CO2 equivalent, sensor resistance, and TVOC as processed values. Important symbols are `struct ams_iaqcore_reading`, one-second read throttling via `last_update`, and `ams_iaqcore_get_measurement()` caching data for up to one second per datasheet limits. Integration role is a simple polled sensor driver; main risk is that `i2c_transfer()` is treated as successful only if return value equals `AMS_IAQCORE_DATA_SIZE`, which is unusual because I2C transfer APIs typically return message count rather than bytes.
