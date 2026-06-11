# Research: sources/bpf-next/drivers/iio/gyro/st_gyro_core.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/st_gyro_core.c`
Purpose: common ST gyroscope implementation covering multiple chip variants over I2C/SPI via the ST sensor framework.
Important symbols: `st_gyro_sensors_settings[]` is the key per-chip table defining WAI values, supported names, ODR/full-scale tables, register masks, DRDY routing, and boot times; channels expose XYZ plus timestamp with mount-matrix ext info; `st_gyro_common_probe()` verifies ID, initializes settings, allocates ring/trigger, and registers the device.
Dependencies/integration: deep dependency on `st_sensors` common code for bus access, probe helpers, full-scale/ODR programming, debugfs reg access, and trigger validation; exported namespace `IIO_ST_SENSORS`.
Risks/study notes: many chips share the same WAI and differ only by name table entry, so correct wrapper naming is critical; supported scales differ slightly (`245` vs `250` dps) across variants and are encoded here.
