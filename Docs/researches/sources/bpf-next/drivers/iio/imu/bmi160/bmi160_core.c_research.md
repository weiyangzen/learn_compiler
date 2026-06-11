# Research: sources/bpf-next/drivers/iio/imu/bmi160/bmi160_core.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi160/bmi160_core.c`
Purpose: main BMI160/BMI120 IIO core implementing raw reads, scale/ODR control, triggered capture, regulator-managed bring-up, and interrupt routing through regmap. Important symbols are the register tables (`bmi160_regs[]`), scale/ODR lookup tables, `bmi160_chip_init()`, `bmi160_trigger_handler()`, `bmi160_config_pin()`, and exported helpers `bmi160_core_probe()`, `bmi160_enable_irq()`, `bmi160_probe_trigger()`. Integration role: bus drivers only provide regmap/name/transport flag; all IIO channels, sysfs attributes, trigger setup, and PM live here. Risks/study notes: triggered capture walks active channels by scan index against a fixed data-register base that includes unimplemented external-magnetometer positions, so the current visible channel table wisely exposes only accel+gyro; SPI also requires a dummy read after reset before chip-id access.
