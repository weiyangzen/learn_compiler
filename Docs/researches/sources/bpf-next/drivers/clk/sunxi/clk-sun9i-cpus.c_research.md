# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun9i-cpus.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun9i-cpus.c`
Implements the A80 CPUS clock as a custom composite-style clock with a standard mux front-end plus a custom rate block that applies both a normal divider and a PLL4-only pre-divider. Important symbols are the register field macros, `struct sun9i_a80_cpus_clk`, `sun9i_a80_cpus_clk_round()`, and `sun9i_a80_cpus_clk_determine_rate()`, which scans parents and chooses the highest achievable child rate not exceeding the request. Integration role is the CPU-side system clock; visible risks are limited validation of `of_clk_parent_fill()` return values and the fact that `set_rate()` derives pre-divider behavior from the currently programmed parent mux, so correctness relies on expected mux/rate programming order.
