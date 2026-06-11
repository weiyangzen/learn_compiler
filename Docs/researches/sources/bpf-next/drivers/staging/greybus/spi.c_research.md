# Research: sources/bpf-next/drivers/staging/greybus/spi.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/spi.c`
- Purpose: thin Greybus SPI PHY driver that creates/enables a connection and delegates nearly all SPI controller behavior to `spilib`.
- Key symbols: global `spilib_ops` hook, `gb_spi_probe()`, `gb_spi_remove()`.
- Dependencies/integration: uses `gb_connection_create/enable/disable/destroy`, then calls `gb_spilib_master_init()` / `gb_spilib_master_exit()`; attaches per-device connection state via `gb_gbphy_set_data()`.
- Risks/study notes: `spilib_ops` is file-static and not initialized in this file, so hardware prepare/unprepare behavior depends on some external assignment not shown here; otherwise this file is mostly lifecycle glue.
