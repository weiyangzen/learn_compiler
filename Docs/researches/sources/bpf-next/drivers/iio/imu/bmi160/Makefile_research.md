# Research: sources/bpf-next/drivers/iio/imu/bmi160/Makefile

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi160/Makefile`
Purpose: build wiring for BMI160 objects. `bmi160_core.o` is always tied to `CONFIG_BMI160`, while `bmi160_i2c.o` and `bmi160_spi.o` are added only for their bus configs. Integration role: confirms the core/bus split used by the source files.
