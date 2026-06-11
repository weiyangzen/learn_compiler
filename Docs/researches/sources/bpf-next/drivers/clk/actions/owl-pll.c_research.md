# Research: sources/bpf-next/drivers/clk/actions/owl-pll.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-pll.c`
Implements OWL PLL behavior for three cases: table-driven PLLs, programmable multiplier PLLs, and fixed-frequency PLLs (`width == 0`). `owl_pll_determine_rate()` chooses a target value, `owl_pll_recalc_rate()` reads back hardware state, gate-style enable/disable uses a bit in the same register, and `owl_pll_set_rate()` writes the multiplier/table value then delays `pll_hw->delay` microseconds. Dependencies are regmap, clock framework helpers, and SoC-provided tables/limits. Risks/study notes: `set_rate()` clears with `~mul_mask(pll_hw)` instead of a shift-adjusted mask, which deserves scrutiny for nonzero `shift`; all regmap accesses are unchecked.
