# Research: sources/bpf-next/drivers/clk/analogbits/wrpll-cln28hpc.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/analogbits/wrpll-cln28hpc.c`
Reusable configuration library for the CLN28HPC wide-range PLL, not a standalone hardware driver. It defines operating bounds, computes filter range, feedback-divider behavior, `DIVQ`, cached parent-rate metadata, full rate configuration (`wrpll_configure_for_rate()`), output-rate reconstruction, and lock-time reporting; exported GPL symbols are the library ABI. Dependencies are the public header `linux/clk/analogbits-wrpll-cln28hpc.h` plus math helpers. Risks/study notes: external feedback mode is explicitly unsupported in `wrpll_calc_output_rate()`, `__wrpll_calc_divq()` uses `0` as an error sentinel, and callers must provide a preinitialized `wrpll_cfg`.
