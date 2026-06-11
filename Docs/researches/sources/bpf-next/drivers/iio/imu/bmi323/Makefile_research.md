# Research: sources/bpf-next/drivers/iio/imu/bmi323/Makefile

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi323/Makefile`
Purpose: build wiring for BMI323 objects. `bmi323_core.o` is common; `bmi323_i2c.o` and `bmi323_spi.o` are optional transport layers. Integration role: confirms the expected file/module split even though only the header is visible here.
