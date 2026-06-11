# Research: sources/bpf-next/drivers/iio/chemical/atlas-ezo-sensor.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/atlas-ezo-sensor.c`
I2C driver for Atlas Scientific EZO sensor modules with per-variant channel tables and integration delays. Key symbols are `atlas_ezo_device`, `atlas_ezo_sanitize()` removing decimal points from ASCII responses, and per-device tables for CO2, O2, and humidity modules. Integration role is a direct-mode ASCII-over-I2C parser; risks include type gating in `atlas_ezo_read_raw()` that rejects non-`IIO_CONCENTRATION` channels even though a humidity channel table exists, suggesting the humidity variant is likely broken in the visible code.
