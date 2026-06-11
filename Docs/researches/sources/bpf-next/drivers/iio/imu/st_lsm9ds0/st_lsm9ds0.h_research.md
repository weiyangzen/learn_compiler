# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0.h

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0.h`
Purpose: small shared header for the LSM9DS0 wrapper. `struct st_lsm9ds0` stores the device, name, IRQ, child accel/magn `iio_dev`s, and regulator handles, and `st_lsm9ds0_probe()` is the common entry point. Integration role is just enough shared state for the bus frontends and the common probe.
