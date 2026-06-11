# Research: sources/bpf-next/include/linux/iio/common/st_sensors_i2c.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/st_sensors_i2c.h`
- Purpose: I2C transport-specific configuration hook for the ST shared sensor library.
- Important symbols: `st_sensors_i2c_configure()`.
- Dependencies/integration: depends on `i2c_client` plus the common ST sensor framework header.
- Risks: transport config is split out, so callers must invoke the right configure helper before generic init/probe flows.
- Study notes: very small transport adapter header.
