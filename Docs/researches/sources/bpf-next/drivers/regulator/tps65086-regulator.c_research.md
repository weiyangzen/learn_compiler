# Research: sources/bpf-next/drivers/regulator/tps65086-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65086-regulator.c`
Purpose: TPS65086 family regulator/switch driver with chip-ID-specific descriptor tables and per-node tweaks for 25 mV buck steps and decay mode. Key structures are `struct tps65086_regulator`, `struct tps65086_regulator_config`, the large static config arrays per chip ID, and `tps65086_of_parse_cb()` which mutates descriptor linear ranges and writes decay bits through regmap. Dependencies/integration: platform child of TPS65086 MFD, regulator core, OF parsing via `of_parse_cb`, chip identification from parent `tps65086->chip_id`. Risks/study notes: descriptor arrays are mutable global state, so per-device DT parsing changes shared tables; that is acceptable only if a single instance or identical configs are assumed.
