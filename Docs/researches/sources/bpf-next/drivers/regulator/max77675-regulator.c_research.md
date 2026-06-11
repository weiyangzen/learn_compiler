# Research: sources/bpf-next/drivers/regulator/max77675-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77675-regulator.c`
- Purpose: newer ADI I2C regulator driver for MAX77675, exposing four SBB rails plus global chip configuration and basic fault reporting.
- Important symbols/config: extensive register/bit definitions back `max77675_apply_config()` for global EN mode, latency, drive strength, DVS slew, debounce, reset time, bias, and SIMO-LDO behavior; per-regulator DT parsing uses `adi,fps-slot` and `adi,fixed-slew-rate`; regulators all use the 25mV range constants despite separate 12.5mV definitions existing.
- Dependencies/integration: pure I2C/regmap/regulator driver with a manual scan of `regulators` child nodes before `devm_regulator_register`; `max77675_get_error_flags()` maps global interrupt bits to regulator errors without installing an IRQ handler.
- Risks/study notes: duplicated `MAX77675_STAT_STAT_EN_*` defines and many unused macros suggest churn; the 12.5mV range constants are visible but unused, so current driver only models one step-size mode; fault handling is polling-only and `INT_GLBL` is not cleared here.
