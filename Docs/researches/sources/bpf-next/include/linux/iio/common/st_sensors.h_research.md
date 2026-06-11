# Research: sources/bpf-next/include/linux/iio/common/st_sensors.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/st_sensors.h`
- Purpose: major shared library header for STMicroelectronics IIO sensors across accel/gyro/magnetometer/pressure devices.
- Important symbols: device-name constants, buffer sizing/constants, channel-construction macros, many config structs (`st_sensor_odr`, `st_sensor_fullscale`, `st_sensor_bdu`, `st_sensor_data_ready_irq`, `st_sensor_settings`, `st_sensor_data`), trigger helpers, generic configuration APIs, sysfs helpers, and per-sensor-family probe/settings lookup declarations.
- Dependencies/integration: depends on I2C/SPI, IIO triggers/regmap/regulators, platform data, IRQ handling, and optional buffer/trigger configs. This is effectively a framework for ST sensor drivers.
- Risks: lots of driver policy is encoded in static settings tables referenced through `st_sensor_settings`. Incorrect masks/addresses or mismatched `wai` tables will break probe or runtime config silently.
- Study notes: start with `st_sensor_settings` and `st_sensor_data`; most common helper APIs mutate those fields.
