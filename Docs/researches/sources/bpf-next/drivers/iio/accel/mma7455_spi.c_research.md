# Research: sources/bpf-next/drivers/iio/accel/mma7455_spi.c

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/mma7455_spi.c`
Purpose: SPI transport frontend for the MMA7455 core.

- `mma7455_spi_probe()` creates SPI regmap from `mma7455_core_regmap` and passes `id->name` into the shared probe.
- Remove path delegates to `mma7455_core_remove()`.
- SPI ID table supports `"mma7455"` and `"mma7456"`; there is no OF match table in this file.
- Integration role: bus glue only; all semantics are in `mma7455_core.c`.
- Risk: assumes `spi_get_device_id(spi)` is non-NULL and uses `id->name` unconditionally.
- Study note: transport symmetry with the I2C wrapper is high, except naming and match style.
