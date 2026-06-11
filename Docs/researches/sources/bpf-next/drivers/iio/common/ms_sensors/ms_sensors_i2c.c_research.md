# Research: sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.c`
Shared I2C algorithms for several Measurement Specialties sensors: reset, PROM reads, ADC conversions, serial-number reads, resolution/heater/battery sysfs support, humidity/temperature conversions, PROM CRC, and temperature/pressure compensation. Important symbols are `ms_sensors_convert_and_read()`, `ms_sensors_read_serial()`, `ms_sensors_ht_read_temperature()`, `ms_sensors_ht_read_humidity()`, `ms_sensors_tp_read_prom()`, and `ms_sensors_read_temp_and_pressure()`. Dependencies are the companion header data structs, I2C/SMBus helpers, and consumer-specific resolution indices/hardware descriptors. Study notes: this file carries most of the numeric datasheet logic; CRC/compensation paths are reusable but fragile, so consumers must pass correct PROM layouts and conversion commands.
