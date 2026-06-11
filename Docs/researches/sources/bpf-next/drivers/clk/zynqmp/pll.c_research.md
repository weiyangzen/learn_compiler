# Research: sources/bpf-next/drivers/clk/zynqmp/pll.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clk/zynqmp/pll.c`
- Purpose/integration: ZynqMP PLL node with integer/fractional mode control delegated to firmware; provides `determine_rate`, `recalc_rate`, `set_rate`, and gate-style enable/disable.
- Key points/risks/study notes: important symbols are `PLL_FBDIV_MIN..MAX`, VCO range constants, `PLL_MODE_INT/FRAC`, and the `set_pll_mode` flag that forces a re-enable after fractional-mode changes. The largest visible risk is semantic: `zynqmp_pll_set_rate()` returns the programmed rate on success, but `clk_ops.set_rate` is an `int` status callback, so positive “success” values are suspicious.
