# Research: sources/bpf-next/drivers/iio/common/scmi_sensors/scmi_iio.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/scmi_sensors/scmi_iio.c`
Generic SCMI sensor-to-IIO bridge for 3-axis accelerometer and gyroscope sensors, with notifier-driven buffered capture, direct raw reads, and writable sampling-frequency derived from SCMI interval encoding. Important symbols are `struct scmi_iio_priv`, `scmi_iio_sensor_update_cb()`, `scmi_iio_set_odr_val()/get_odr_val()`, `scmi_iio_read_channel_data()`, `scmi_alloc_iiodev()`, and `scmi_iio_dev_probe()`. Dependencies include SCMI sensor protocol ops, notifier registration, IIO kfifo buffers, and per-axis metadata from `scmi_sensor_info`; only 3-axis accel/gyro types are accepted. Risks/study notes: interval conversion math is nontrivial and string-length based when choosing exponent/multiplier; registration loop may create multiple IIO devices from one SCMI node, but probe returns the last registration status.
