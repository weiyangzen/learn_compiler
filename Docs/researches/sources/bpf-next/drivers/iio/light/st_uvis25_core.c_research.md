# Research: sources/bpf-next/drivers/iio/light/st_uvis25_core.c

Source group: `group-001955-b0c4758ff2d3`
Grouped report: `Docs/researches/groups/group-001955-b0c4758ff2d3_research.md`

## `sources/bpf-next/drivers/iio/light/st_uvis25_core.c`
- Purpose: Core UVIS25 implementation providing a single processed UV index channel, optional triggered buffer support, suspend/resume hooks, and exported reusable probe logic for both I2C and SPI wrappers.
- Important symbols/config: `st_uvis25_check_whoami()`, `st_uvis25_set_enable()`, `st_uvis25_read_oneshot()`, `st_uvis25_allocate_trigger()`, `st_uvis25_allocate_buffer()`, and `st_uvis25_init_sensor()`; one-shot reads enable the sensor, wait `1500 ms`, then disable before reading to avoid IRQ races.
- Dependencies/integration/risks: depends on `regmap`, IIO triggered buffers/triggers, and IRQ polarity detection via `irq_get_trigger_type()`; notable risks are the long synchronous sleep in direct reads, manual IRQ masking around one-shot access, and the fact that only an 8-bit processed sample is surfaced.
