# Research: sources/bpf-next/drivers/iio/imu/kmx61.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/kmx61.c`
Purpose: full IIO driver for the KMX61 accelerometer/magnetometer, with raw reads, scale/ODR configuration, buffered triggers, motion events, and runtime PM. Important state lives in `struct kmx61_data`; notable helpers are `kmx61_set_mode()`, `kmx61_set_odr()`, `kmx61_set_power_state()`, `kmx61_setup_new_data_interrupt()`, and `kmx61_setup_any_motion_interrupt()`, while channel macros encode 12-bit accel and 14-bit magnetometer layouts. Dependencies are SMBus I2C access, IIO core/trigger/buffer/event APIs, and PM runtime; integration splits the chip into two `iio_dev` instances plus three triggers (`acc_dready`, `mag_dready`, `any-motion`). Risks/study notes: many register writes require both engines in standby first, PM state (`acc_ps`/`mag_ps`) and hardware standby state (`acc_stby`/`mag_stby`) are tracked separately, IRQ top-half polls triggers while threaded bottom-half emits threshold events, and some state transitions short-circuit when motion events and motion trigger interact.
