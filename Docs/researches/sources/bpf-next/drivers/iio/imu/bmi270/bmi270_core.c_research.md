# Research: sources/bpf-next/drivers/iio/imu/bmi270/bmi270_core.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi270/bmi270_core.c`
Purpose: BMI260/BMI270 IIO core with firmware download, accel/gyro/temp channels, triggered buffering, step counter support, and motion/no-motion/step-watermark event plumbing. Important symbols are the large register/bitfield map, feature-register paging helpers (`bmi270_*feature_reg()`), scale/ODR tables, `bmi270_write_calibration_data()`, `bmi270_trigger_probe()`, event config/value handlers, and `bmi270_irq_thread_handler()`. Integration role: after bus-specific regmap setup, the core validates chip ID, loads Bosch init-data firmware, configures IMU power/ODR, optionally wires INT1/INT2 as an IIO trigger plus event source, and registers buffered/event-capable channels. Risks/study notes: initialization hard-depends on external firmware files and specific timing delays, feature-register access is mutex-serialized because it reuses shared page/address state, and step/motion semantics are partly split between feature regs and interrupt-map regs, so enable paths must stay consistent.
