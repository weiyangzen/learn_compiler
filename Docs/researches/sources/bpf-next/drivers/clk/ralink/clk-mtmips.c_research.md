# Research: sources/bpf-next/drivers/clk/ralink/clk-mtmips.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/ralink/clk-mtmips.c`
Purpose: shared clock/reset driver for multiple older MTMIPS/Ralink SoCs, using per-SoC data tables plus SoC-specific `recalc_rate` callbacks.

- Important symbols: `struct mtmips_clk_data` parameterizes each compatible; `*_clks_base`, `*_fixed_clocks`, `*_factor_clocks`, `*_pherip_clks` define per-SoC topology; `mtmips_clk_init()` handles early OF registration, while `mtmips_clk_probe()` only installs reset support at platform time.
- Dependencies: syscon/regmap, CCF fixed/factor clocks, OF registration, reset-controller framework, many SoC-specific register layouts encoded in helper functions.
- Integration role: acts as the canonical root/peripheral clock provider for numerous legacy SoCs and adjusts MT7620 register fields during early init to preserve USB behavior in sleep (`mtmips_clk_regs_init()`).
- Risks: heavy use of `BUG()` for impossible register states; lots of global/static mutable arrays reused across compatibles; “pherip” typo is pervasive but harmless; probe does not re-register clocks, so the early path is mandatory for usable clocks.
- Study notes: this is largely a table-driven dispatcher around a common early-init scaffold, with rate logic embedded per family.
