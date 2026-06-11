# Research: sources/bpf-next/drivers/iio/imu/smi330/Makefile

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/smi330/Makefile`
Purpose: object composition for the SMI330 driver set. `smi330_core.o` is built for `CONFIG_SMI330`, while transport shims are emitted separately as `smi330_i2c.o` and `smi330_spi.o`. Integration role is standard Linux kernel layering: shared core plus per-bus frontends.
