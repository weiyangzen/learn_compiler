# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_core.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_core.c`
Purpose: main ST sensor utility library for power, ODR/full-scale configuration, DT/platform parsing, direct reads, sysfs helpers, and interrupt routing setup. Important symbols: `st_sensors_set_odr()`, `st_sensors_set_enable()`, `st_sensors_set_dataready_irq()`, `st_sensors_init_sensor()`, `st_sensors_read_info_raw()`, `st_sensors_verify_id()`, and sysfs “available” printers are the key exported entry points. Dependencies: regmap, regulators, firmware node properties (`st,drdy-int-pin`, `drive-open-drain`), mutex locking, and large sensor capability tables carried in `struct st_sensor_settings`. Integration role: downstream ST accelerometer/gyro/etc. drivers supply settings tables and use this file to standardize probe/init/user ABI behavior. Risks: many operations depend on capability fields being populated correctly; mismatched `odr`, `pw`, `drdy_irq`, or `fs` descriptors would silently misprogram hardware. Study notes: read `st_sensors_init_sensor()` as the canonical probe sequence; it shows the intended ordering of disable, DRDY off, full-scale, ODR, BDU/DAS, interrupt electrical mode, and axis enable.
