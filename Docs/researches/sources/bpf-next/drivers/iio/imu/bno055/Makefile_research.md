# Research: sources/bpf-next/drivers/iio/imu/bno055/Makefile

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bno055/Makefile`
- Purpose: build wiring for BNO055 objects.
- Important symbols/config: `bno055.o` is the shared core object under `CONFIG_BOSCH_BNO055`; `bno055_ser.o` aggregates `bno055_ser_core.o` plus optional `bno055_ser_trace.o`; `CFLAGS_bno055_ser_trace.o := -I$(src)` exists so `define_trace.h` finds the local header.
- Dependencies/integration: separate module outputs are `bno055_ser` and `bno055_i2c`, both depending on the common symbol namespace `IIO_BNO055`.
- Risks/study notes: trace support is conditional on `CONFIG_TRACING`; that matters because the serial backend emits tracepoints for fragile protocol debugging.
