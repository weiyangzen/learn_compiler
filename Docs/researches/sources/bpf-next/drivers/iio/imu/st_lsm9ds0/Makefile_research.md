# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Makefile

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Makefile`
Purpose: object layout for the LSM9DS0 wrapper driver. `st_lsm9ds0_core.o` is the shared logic, with separate I2C and SPI frontends. Study note: this mirrors the “thin bus shim + common core” pattern seen elsewhere, but the core here mainly delegates into external ST sensor libraries.
