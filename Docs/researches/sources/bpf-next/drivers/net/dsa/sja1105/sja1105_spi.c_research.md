# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_spi.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_spi.c`
Purpose: provides the SPI transport layer, static configuration upload/reset logic, register maps, and per-chip `sja1105_info` descriptors tying the whole driver together.

Important symbols/configuration: `sja1105_xfer` chunks SPI payloads according to controller limits, packs message headers via `sja1105_spi_message_pack`, and optionally requests software PTP timestamps on transfers; `sja1105_xfer_buf`, `_u64`, `_u32` are typed helpers used everywhere else; `sja1105et_reset_cmd`, `sja1105pqrs_reset_cmd`, `sja1110_reset_cmd` issue family-specific resets; `sja1105_inhibit_tx` gates egress before resets; `static_config_buf_prepare_for_upload` validates and packs the static config plus final CRC; `sja1105_static_config_upload` performs reset/upload/status retry loops; `sja1105*_regs` tables define raw addresses; `sja1105*_info` structures define capabilities, callbacks, and register maps per chip variant.

Dependencies: depends on Linux SPI core, packing helpers, static-config packing/validation/CRC routines, many callbacks defined in other files (clocking, PTP packers, FDB ops, dynamic ops, MDIO ops, timestamp handlers).

Integration role: this file is the hardware abstraction foundation. Almost every other source file reaches hardware through these helpers, and `sja1105_info` is the dispatch object consumed by probe/setup/runtime code.

Risks: SPI chunking and header packing are fundamental correctness points; any mistake corrupts all device access. Static upload retry logic checks only selected status bits, so status-map correctness is critical. `sja1105_info` tables are large cross-file integration objects; wrong callback/register/capability assignments would misconfigure whole chip families.

Study notes: the most important reading order is `sja1105_xfer*` -> `sja1105_static_config_upload` -> `sja1105*_info`. The info tables are effectively the per-SoC ABI manifest for this driver subset.
