# Research: sources/bpf-next/drivers/clk/axs10x/i2s_pll_clock.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/axs10x/i2s_pll_clock.c`
Purpose: dedicated AXS10X I2S PLL driver with a small table of approved output rates for two specific parent frequencies. Important symbols: register offsets `PLL_IDIV_REG`..`PLL_ODIV1_REG`, config tables `i2s_pll_cfg_27m` and `i2s_pll_cfg_28m`, `i2s_pll_get_cfg()`, and `i2s_pll_ops`. Dependencies: platform resources, OF parent clock name, MMIO accessors, and the common clock framework. Integration/risk/study notes: rate selection is table-driven and rejects unsupported `(parent_rate, output_rate)` pairs; `i2s_pll_get_value()` decodes split low/high fields by summing them, so hardware encoding must match exactly, and there is no lock/wait step after programming registers.
