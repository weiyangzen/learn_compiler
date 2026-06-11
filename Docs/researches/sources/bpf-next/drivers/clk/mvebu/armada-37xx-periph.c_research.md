# Research: sources/bpf-next/drivers/clk/mvebu/armada-37xx-periph.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-37xx-periph.c`
- Purpose: complex peripheral-clock driver for Armada 37xx northbridge/southbridge blocks, modeling mux/divider/gate composites plus a DVFS-aware CPU clock view.
- Important symbols: register layout (`TBG_SEL`, `DIV_SEL*`, `CLK_SEL`, `CLK_DIS`); declarative macros build static `clk_mux`, `clk_gate`, `clk_divider`, `clk_double_div`, and `clk_pm_cpu` fragments; `armada_3700_add_composite_clk()` binds them into composites at probe time.
- Dependencies/integration: DT compatibles `"marvell,armada-3700-periph-clock-nb"` and `-sb`; depends on TBG parent clocks, syscon `"marvell,armada-3700-nb-pm"` for DVFS state, and common CCF composite helpers.
- Risks/study notes: DVFS-aware CPU clock has a 20 ms workaround path when jumping from low-load levels to L0 on 1/1.2 GHz systems; `clk_pm_cpu_set_rate()` returns `rate` instead of `0` on success, which is unusual for `clk_ops.set_rate`; suspend/resume manually snapshots six registers and replays them in a specific order.
