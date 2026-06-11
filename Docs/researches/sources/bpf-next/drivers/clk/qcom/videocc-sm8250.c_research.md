# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8250.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8250.c`
Purpose: SM8250 VideoCC driver with two Lucid PLLs, high-performance MVS0/MVS1 sources, read-only divider clocks, resets, and four GDSCs.

- Important symbols: dual PLL configs `video_pll0_config`/`video_pll1_config`; `video_cc_mvs0_clk_src` and `video_cc_mvs1_clk_src` reach >1 GHz; divider nodes use `clk_regmap_div_ro_ops`; resets include both BCRs and per-clock ARES signals.
- Dependencies: QCOM alpha PLL, branch, RCG, regmap-divider, reset, GDSC, runtime PM helpers.
- Integration role: models more hierarchical clocking: PLL -> RCG -> RO divider -> branch gate -> powered block; probe enables AHB/XO always-on clocks before common registration.
- Risks: `pm_runtime_put()` rather than `_sync()` on one error path differs from SM8150; read-only divider clocks assume firmware/hardware programs divisors elsewhere; no DT variant branching despite broad high-end use.
- Study notes: this is the transition to “compute/video accelerator” style clock trees with multiple core/c-subcore domains.
