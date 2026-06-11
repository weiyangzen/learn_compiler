# Research: sources/bpf-next/drivers/iio/magnetometer/rm3100-core.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/rm3100-core.c`
- Purpose: shared RM3100 core for I2C/SPI with direct reads, continuous-measurement buffered mode, optional IRQ-backed DRDY handling, and programmable sample rate/cycle count.
- Important symbols/config: reg ranges/tables exported for bus regmaps, `rm3100_wait_measurement()`, `read_mag()`, sample-rate table with conversion times, `set_cycle_count()` scale coupling, buffer pre/post-enable using `CMM`, trigger handler repacking 24-bit samples into scan layout. Dependencies/integration: IIO buffers/triggers, regmap, completion+mutex, exported namespace `IIO_RM3100`. Risks/study notes: frequency changes while buffered require CMM restart; scale is tied to cycle count and implicitly adjusted when switching to/from 600 Hz.
