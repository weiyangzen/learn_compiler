# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_shub.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_shub.c`
Purpose: sensor-hub support for external I2C slaves behind the IMU’s embedded controller, currently oriented around magnetometers. Important symbols are the external device table `st_lsm6dsx_ext_dev_table`, the SLV0 one-shot read/write helpers, `st_lsm6dsx_shub_set_enable()`, `st_lsm6dsx_shub_read_raw()/write_raw()`, and `st_lsm6dsx_shub_probe()`. Dependencies are accelerometer-triggered hub transactions, page switching, external-device config tables, and core FIFO integration via external sensor IDs. Risks/study notes: hub transactions are serialized through `page_lock` and depend on accel ODR timing, channel configuration for FIFO reads is dynamic and sensitive to enabled external devices, and only devices present in the static table are discoverable.
