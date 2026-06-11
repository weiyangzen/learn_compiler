# Research: sources/bpf-next/drivers/iio/imu/smi330/smi330_core.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_core.c`
Purpose: main Bosch SMI330 logic for channel definition, config read/write, reset/init, IRQ setup, trigger control, and buffered acquisition. Important symbols are the attribute tables (`smi330_*_attr`), config helpers `smi330_get/set_sensor_config()`, IRQ path `smi330_irq_thread_handler()`, trigger handler `smi330_trigger_handler()`, and probe entry `smi330_core_probe()`. Dependencies are regmap, fwnode IRQ naming (`INT1`/`INT2`), IIO triggered buffers, and exported namespace `IIO_SMI330`; integration is a single accel+gyro+temp `iio_dev` that can run in polling or data-ready-trigger mode. Risks/study notes: chip ID mismatch is non-fatal, `regmap_bulk_read(..., SMI330_SCAN_LEN)` assumes contiguous accel+gyro register layout and excludes temp from buffered capture, config writes validate via `ERR_REG`, and IRQ polarity/latch mode is inferred from Linux IRQ trigger type plus optional `drive-open-drain`.
