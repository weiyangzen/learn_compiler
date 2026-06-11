# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.h

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.h`
- Purpose: shared FIFO data structures and helper declarations for ICM-426xx.
- Important symbols: `struct inv_icm42600_fifo` stores enable bits, effective/requested watermarks, raw FIFO bytes, and decoded sample counts; `struct inv_icm42600_fifo_sensor_data` models one XYZ sample; inline helpers decode big-endian sample words and test the “all -32768 means invalid” sentinel.
- Dependencies/integration: consumed by core, accel, and the unseen gyro unit; sensor-enable bit definitions (`INV_ICM42600_SENSOR_*`) are used across FIFO and scan-mode logic.
- Risks/study notes: the FIFO raw buffer is oversized (`2080`) versus nominal 2 KiB to allow read/cache slack, which matters when reasoning about max reads.
