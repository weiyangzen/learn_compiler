# Research: sources/bpf-next/drivers/regulator/tps6524x-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps6524x-regulator.c`
Purpose: SPI PMIC regulator driver for TPS6524x implementing its unusual framed 12/16/4-bit command/status protocol directly rather than via regmap. Important symbols are low-level `__read_reg()`, `__write_reg()`, `rmw_protect()` with `REG_WRITE_ENABLE`, `struct field`, `struct supply_info`, and generic ops over static tables for DCDC/LDO/USB/LCD rails and current limits. Dependencies/integration: SPI core, regulator core, platform init data; driver constructs `regulator_desc`s dynamically from `supply_info[]`. Risks/study notes: protocol validation relies on status bits like `STAT_CLK`/`STAT_WRITE`/`STAT_WP`; all mutating operations serialize through one mutex because reads and write-enable windows must stay atomic.
