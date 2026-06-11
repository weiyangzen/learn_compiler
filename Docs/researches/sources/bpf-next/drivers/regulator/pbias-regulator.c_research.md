# Research: sources/bpf-next/drivers/regulator/pbias-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/pbias-regulator.c`
- Purpose: simple syscon-backed regulator driver for TI PBIAS controls used by MMC/SIM I/O domains on OMAP/DRA platforms.
- Important symbols: `struct pbias_reg_info` defines enable bits, voltage-mode bits, fixed enable timing, and voltage tables; `pbias_matches[]` maps DT child names to those static definitions; `pbias_of_data` supplies per-compatible syscon register offsets.
- Voltage/control model: only two-state table-based voltage selection is supported, using the same syscon register offset for both `vsel_reg` and `enable_reg`; descriptor fields are populated dynamically in probe from the matched `pbias_reg_info`.
- Dependencies/integration: depends on DT child matching through `of_regulator_match()` and a `syscon` phandle; can fall back to a legacy MMIO resource-derived offset when no compatible-specific data is provided.
- Risks: the legacy resource fallback is explicitly deprecated with a warning; `pbias_matches[]` is static shared state and relies on `of_regulator_match()` reinitializing match entries each probe; the implementation assumes one register offset controls all matched child regulators for a given instance.
- Study notes: this is a good minimal example of dynamic descriptor creation from a small DT match table plus syscon-backed regmap access.
