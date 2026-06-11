# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.c`
- Purpose: shared FIFO/buffer implementation for the ICM-426xx gyro+accel pair, including packet decode, watermark computation, enable/disable sequencing, FIFO reads, and parsed dispatch to sensor-specific consumers.
- Important symbols: `inv_icm42600_fifo_decode_packet()` understands 1-sensor and 2-sensor packet layouts and ODR flags; `inv_icm42600_buffer_update_watermark()` converts per-sensor requested watermarks into a single FIFO byte threshold and tracks effective gyro/accel watermarks; `inv_icm42600_buffer_ops` drives IIO buffer lifecycle.
- Dependencies/integration: called by both accel and gyro IIO devices, and by the core IRQ thread when FIFO threshold fires. Timestamp alignment is delegated to `inv_sensors_timestamp_*` helpers before calling sensor-specific FIFO parsers.
- Risks/study notes: watermark logic is subtle because FIFO latency must satisfy both sensors simultaneously. The code assumes usable period relationships between supported ODRs and explicitly notes that 500 Hz is exceptional, so this arithmetic deserves care when extending tables.
