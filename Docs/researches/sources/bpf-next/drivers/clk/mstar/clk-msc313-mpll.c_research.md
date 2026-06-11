# Research: sources/bpf-next/drivers/clk/mstar/clk-msc313-mpll.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mstar/clk-msc313-mpll.c`
- Purpose: MPLL driver using regmap/regmap-field to expose the base PLL output and a set of fixed-factor divided outputs.
- Important symbols: `msc313_mpll_recalc_rate()` reads input divider, output divider, and two loop divider fields; `output_dividers[]` creates child outputs like `name_div_2`, `name_div_3`, etc.
- Dependencies/integration: DT compatible `"mstar,msc313-mpll"`; requires `REGMAP_MMIO`; publishes `clk_hw_onecell_data` via `of_clk_hw_onecell_get`.
- Risks/study notes: `NUMOUTPUTS` is `ARRAY_SIZE(output_dividers) + 1` and includes the raw MPLL clock at index 0; `recalc_rate()` treats zero output divider as `1`, which may mask bad hardware state.
