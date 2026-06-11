# Research: sources/bpf-next/drivers/iio/accel/dmard10.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/dmard10.c`
I2C driver for Domintech ARD10 using a vendor-style reset/activation/shutdown sequence. Important symbols are `dmard10_reset()` and `dmard10_shutdown()`, which write multi-byte command sequences over `i2c_master_send`, and `dmard10_read_raw()`, which reads an 8-byte block from `DMARD10_REG_STADR` because direct axis registers return zero. Dependencies are SMBus plus raw I2C transfer APIs and IIO direct mode. Integration role: probe identifies the device using special POR values in two registers, runs the reset sequence, and registers a fixed-scale 3-axis accelerometer. Risks/study notes: chip identification is unusual and fragile, based on reset-state values rather than WHO_AM_I; block layout assumptions are transport-critical; and all operational knowledge is encoded in opaque constants from the Android driver.
