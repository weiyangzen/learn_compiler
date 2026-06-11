# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_trigger.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_trigger.c`
Purpose: trigger/FIFO control for Invensense MPU60x0/9x50 IIO devices, including scan-mask decoding, runtime power transitions, FIFO enable/disable, and threaded IRQ handling. Key symbols are `inv_scan_query_*`, `inv_mpu6050_prepare_fifo()`, `inv_mpu6050_set_enable()`, and the two-stage IRQ path `inv_mpu6050_interrupt_timestamp()` / `inv_mpu6050_interrupt_handle()`. Dependencies are the shared `inv_mpu6050_state`, `regmap`, PM runtime, and IIO trigger/event APIs; integration role is to turn selected accel/gyro/temp/magnetometer channels into buffered trigger-driven capture. Risks/study notes: behavior differs by `chip_type`, `active_scan_mask == NULL` is a special “trigger-only” path, WoM and data-ready IRQs share handling, and error paths rely on balanced `pm_runtime_put_autosuspend()`.
