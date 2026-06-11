# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i3c.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i3c.c`
Purpose: I3C transport frontend for a narrow subset of LSM6DSx devices. It matches by vendor/product IDs, creates an 8-bit I3C regmap, and calls `st_lsm6dsx_probe()` with `irq = 0`, implying software-trigger fallback unless the core can do more without an IRQ. Study note: only `LSM6DSO` and `LSM6DSR` are enumerated here.
