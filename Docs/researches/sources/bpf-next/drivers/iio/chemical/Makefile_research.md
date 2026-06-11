# Research: sources/bpf-next/drivers/iio/chemical/Makefile

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/Makefile`
Build wiring for chemical sensor drivers. It reflects both monolithic drivers and split core/transport arrangements, e.g. `bme680_core.o` with separate `bme680_i2c.o`/`bme680_spi.o`, and the same pattern for `ens160` and `scd30`. Integration-wise this exposes which files are intended as reusable transport-agnostic cores.
