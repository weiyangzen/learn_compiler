# Research: sources/bpf-next/drivers/iio/chemical/sunrise_co2.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sunrise_co2.c`
I2C/regmap driver for Senseair Sunrise CO2 sensors with a custom wake-before-access SMBus sequence, direct CO2/temperature reads, error-status reporting, and calibration trigger sysfs. Key symbols are the custom `sunrise_regmap_bus` read/write hooks, `sunrise_read_word()/write_word()`, `sunrise_calibrate()`, `sunrise_error_status_read()`, `sunrise_channels`, and `sunrise_probe()`. Dependencies are SMBus block/byte access, regmap, IIO ext-info, bus segment locking, and optional `I2C_M_IGNORE_NAK` support to hide expected wakeup NAKs. Risks/study notes: correct wakeup sequencing is essential; calibration uses a long poll timeout with undocumented timing; error status is exposed as a string list, not per-bit attributes.
