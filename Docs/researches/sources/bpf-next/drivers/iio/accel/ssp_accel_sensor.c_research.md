# Research: sources/bpf-next/drivers/iio/accel/ssp_accel_sensor.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/ssp_accel_sensor.c`
- Purpose: thin Samsung sensorhub accelerometer frontend that exposes SSP accelerometer data as an IIO device.
- Important symbols: `ssp_accel_read_raw()` / `ssp_accel_write_raw()` only handle sampling frequency via shared SSP helpers; `ssp_process_accel_data()` delegates frame handling to `ssp_common_process_data()`.
- Configuration/modeling: fixed 3-axis scan layout via `ssp_acc_channels[]`; `ssp_accel_scan_mask[] = { 0x7, 0 }` enables XYZ; timestamp channel appended.
- Dependencies/integration: relies heavily on shared SSP infrastructure from `ssp_sensors.h` and `ssp_iio_sensor.h`; probe installs a kfifo buffer, registers the IIO device, then calls `ssp_register_consumer()` so the hub can feed it.
- Risks: parent device lookup is brittle (`indio_dev->dev.parent->parent`); there is no device-local data path logic here, so correctness depends on shared SSP contracts and buffer formatting.
- Study notes: this file is mostly glue; real semantics live in the shared SSP common layer and hub transport.
