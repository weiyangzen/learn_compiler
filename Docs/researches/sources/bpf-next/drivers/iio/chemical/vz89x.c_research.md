# Research: sources/bpf-next/drivers/iio/chemical/vz89x.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/vz89x.c`
Driver for SGX Sensortech VZ89X/VZ89TE VOC sensors with shared logic and chip-specific frame validation. Important symbols are `struct vz89x_chip_data`, validation helpers `vz89x_measurement_is_valid()`/`vz89te_measurement_is_valid()`, transfer backends `vz89x_i2c_xfer()` and `vz89x_smbus_xfer()`, cache/rate-limiting in `vz89x_get_measurement()`, and resistance decoding in `vz89x_get_resistance_reading()`. Dependencies are I2C or SMBus fallback, IIO direct mode, chip match data from OF/I2C IDs, and once-per-second polling discipline. Study notes: cached data is considered stale/invalid with `-EAGAIN`; validity checks rely on protocol quirks rather than explicit status registers, so vendor behavior changes would be fragile.
