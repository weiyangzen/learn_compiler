# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.h`
Shared FIFO state/types/prototypes for ICM-456xx. It defines sensor-enable bits, `struct inv_icm45600_fifo`, packed `struct inv_icm45600_fifo_sensor_data`, the invalid-sample sentinel and validator, plus the buffer API used by core/gyro/accel; the key study note is that this header is the contract that makes the whole dual-IIO-device FIFO model coherent.
