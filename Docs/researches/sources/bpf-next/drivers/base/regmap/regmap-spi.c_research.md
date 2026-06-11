# Research: sources/bpf-next/drivers/base/regmap/regmap-spi.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-spi.c`
- Purpose/integration: standard SPI regmap transport with synchronous write/read, split gather-write, asynchronous write support via `regmap_async_spi`, and max-transfer adaptation using `spi_max_transfer_size()` / `spi_max_message_size()`. `regmap_get_spi_bus()` may clone the static bus to patch `max_raw_read`/`max_raw_write`, and init wrappers pass `&spi->dev` as both device and bus context.
- Risks/study notes: SPI reads use `read_flag_mask = 0x80` and default big-endian formatting, so caller config must align with device protocol. Async support is transport-only; completion is bridged back into the regmap core by `regmap_spi_complete()` and depends on message lifetime in `regmap_async_spi`.
