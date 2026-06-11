# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-pll.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-pll.c`
- Purpose: programmable PLL driver for JH7110, exposing three PLL outputs backed by syscon/regmap state and preset frequency tables.
- Important symbols/configuration: `struct jh7110_pll_preset`, `jh7110_plls[]`, `jh7110_pll_recalc_rate()`, `jh7110_pll_determine_rate()`, and `jh7110_pll_set_rate()`; debugfs optionally exposes raw register-derived state.
- Dependencies/integration: reads parent syscon via `syscon_node_to_regmap(priv->dev->of_node->parent)`; provider returns `pll[idx]` by dt-binding index.
- Risks/study notes: visible `recalc_rate()` logic appears inverted for integer vs fractional mode (`dacpd/dsmpd` cases), which is worth auditing carefully; `set_rate()` only supports exact preset matches and assumes a 24 MHz parent, so DT/board clock mismatches disable programmability.
