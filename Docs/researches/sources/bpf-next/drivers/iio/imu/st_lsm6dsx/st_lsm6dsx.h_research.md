# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx.h

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx.h`
Purpose: the core internal contract for all LSM6DSx family files. It defines device names/IDs, channel macros, FIFO/timestamp/shub/event configuration structs, runtime state structs (`st_lsm6dsx_sensor`, `st_lsm6dsx_hw`), helper wrappers that serialize page access, and exported cross-file APIs. Dependencies/integration are extensive: core, FIFO, sensor-hub, bus drivers, regulators, mount-matrix helpers, and external slave support all pivot around these structs. Risks/study notes: many per-chip behaviors are table-driven through `st_lsm6dsx_settings`; understanding this header is prerequisite for tracing almost every later code path.
