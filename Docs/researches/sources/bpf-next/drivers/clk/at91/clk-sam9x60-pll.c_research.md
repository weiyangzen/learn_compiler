# Research: sources/bpf-next/drivers/clk/at91/clk-sam9x60-pll.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-sam9x60-pll.c`
Purpose: Newer fractional/divider PLL engine used by SAM9X60-class hardware, including notifier-assisted safe-div changes. Important symbols are `sam9x60_pll_core`, `sam9x60_frac`, `sam9x60_div`, the `PLL_UPDT` programming flow, `sam9x60_frac_pll_compute_mul_frac()`, `sam9x60_div_pll_compute_div()`, and the exported `sam9x60_clk_register_*_pll()` helpers. Dependencies are `regmap`, spinlocks, modern PMC PLL register definitions, SoC-supplied `clk_pll_layout`/`clk_pll_characteristics`, and common clock notifier APIs. Integration role is foundational for `sam9x60.c` and `sam9x7.c`, where most high-speed domains come from these fractional and divider PLL blocks. Risks/study notes: `sam9x60_div_pll_compute_div()` iterates `divid < core->layout->div_mask`, which treats a bitmask as an exclusive bound and may skip the maximum divider value; several `set_rate` paths assume callers already constrained rates through determine-rate.
