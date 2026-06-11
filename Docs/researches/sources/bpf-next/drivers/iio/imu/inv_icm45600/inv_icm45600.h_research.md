# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600.h`
Primary ABI/internal contract header for the ICM-456xx family: register map, enums for modes/FS/ODR, state structs, chip descriptors, temp-channel macro, and exported helper prototypes. Important symbols include `struct inv_icm45600_state`, `struct inv_icm45600_sensor_state`, the virtual 16-bit register scheme (`BANK|ADDR`), FIFO/interrupt/power macros, and exported chip-info/scale tables; it defines the integration surface between transport, core, buffer, accel, and gyro code, with the main study point being mixed direct vs indirect register addressing and pervasive little-endian sensor data.
