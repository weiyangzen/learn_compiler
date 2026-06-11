# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_core.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_core.c`
Purpose: main family driver for ST LSM6DSx/ISM330/ASM330 variants, including static per-chip settings tables, probe/init/reset flow, raw I/O, event handling, IRQ/FIFO orchestration, software-trigger fallback, PM suspend/resume, and device registration. Important symbols are the huge `st_lsm6dsx_sensor_settings[]` table, `st_lsm6dsx_check_whoami()`, `st_lsm6dsx_set_odr()`, event helpers (`st_lsm6dsx_*event*`), `st_lsm6dsx_init_device()`, `st_lsm6dsx_irq_setup()`, and exported `st_lsm6dsx_probe()`. Dependencies are regmap, regulators, mount-matrix helpers, IIO events/buffers, optional sensor-hub support, platform data / firmware properties, and the buffer/shub companion files. Risks/study notes: most behavior is data-driven by the settings table, accel can become a dependency clock source for external slaves, IRQ routing and wake-event enablement are intertwined, and fallback to software-triggered buffers happens when no IRQ or no hardware FIFO exists.
