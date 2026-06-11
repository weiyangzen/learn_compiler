# Research: sources/bpf-next/drivers/input/touchscreen/goodix_berlin_spi.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_spi.c`
- Purpose: SPI transport wrapper for Berlin devices, with custom read/write framing instead of generic regmap SPI helpers.
- Important symbols: SPI framing constants, `goodix_berlin_spi_read()`/`_write()`, per-revision dummy/prefix lengths, and revision tables for `gt9897` and `gt9916`.
- Dependencies/integration: builds a custom regmap backend on top of `spi_sync()`, then reuses `goodix_berlin_probe()` and shared PM/sysfs.
- Risks/study notes: transport correctness depends on `ic_data->read_dummy_len/read_prefix_len`; buffer allocation is per transfer; `max_raw_read/write` are derived from controller transfer limits and framing overhead.
