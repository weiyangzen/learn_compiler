# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/Makefile

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/Makefile`
Object composition for the ICM-45600 driver set. It builds a shared core module (`inv-icm45600.o` with core, buffer, gyro, accel) plus separate transport modules for I2C/SPI/I3C; study notes are mainly linkage-oriented, since symbol export/import namespaces in the C files rely on this split.
