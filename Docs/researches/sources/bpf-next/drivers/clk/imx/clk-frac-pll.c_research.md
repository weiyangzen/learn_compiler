# Research: sources/bpf-next/drivers/clk/imx/clk-frac-pll.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-frac-pll.c`
Purpose: fractional PLL driver for i.MX8M-style PLLs, supporting prepare/unprepare, recalc, determine, and set-rate by programming integer and fractional divider fields. Key helpers are `clk_wait_lock()`, `clk_wait_ack()`, and `imx_clk_hw_frac_pll()`.
Dependencies/integration: uses poll-based lock/ack waits, common clock framework, and direct MMIO field manipulation. It is exported for SoC drivers building PLL roots.
Risks/study notes: the implementation intentionally keeps output divider at 2 for simpler math. `set_rate` assumes the requested rate can be represented by the fixed formula and does not reject approximation beyond generic arithmetic truncation.
