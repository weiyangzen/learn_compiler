# Research: sources/bpf-next/drivers/mfd/tps6594-spi.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tps6594-spi.c`
- Purpose: SPI transport driver for the TPS6594 family, with optional CRC framing and page/read-bit encoding in the SPI header.
- Important symbols/config: module param `enable_crc`; `TPS6594_SPI_PAGE_SHIFT` and `TPS6594_SPI_READ_BIT`; custom regmap `reg_read`/`reg_write` functions build 2-byte SPI headers and append CRC when enabled.
- Dependencies: SPI, CRC8, custom regmap bus ops, shared `tps6594_device_init()`, same OF chip matrix as the I2C frontend.
- Integration role: transport-specific probe identifies chip variant, selects volatile table, initializes regmap, populates CRC table, and reuses the common core.
- Risks: same mutable-static-config issue as the I2C frontend (`tps6594_spi_regmap_config.volatile_table` is reassigned); SPI implementation forces single-read/single-write regmap behavior.
- Study notes: compare with the I2C frontend to see how the family’s CRC feature is transport-agnostic at the core layer but transport-specific on the wire.
