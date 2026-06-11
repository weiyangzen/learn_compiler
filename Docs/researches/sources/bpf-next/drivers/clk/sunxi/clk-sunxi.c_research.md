# Research: sources/bpf-next/drivers/clk/sunxi/clk-sunxi.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sunxi.c`
This is the generic sunxi clock support file: it defines many factor formulas (PLL1/5/6, AHB, APB1, display), generic setup helpers for factor clocks, muxes, divider clocks, and “PLL plus leaf dividers” composites, then binds them with many `CLK_OF_DECLARE()` entries. The important abstractions are `struct factors_data`/`clk_factors_config`, `sunxi_factors_clk_setup()`, `sunxi_mux_clk_setup()`, `sunxi_divider_clk_setup()`, and `sunxi_divs_clk_setup()`, which together cover most legacy sunxi root-clock topologies. Visible risks: `sun6i_get_ahb1_factors()` uses `__roundup_pow_of_two(div)` as if it were a shift count in the non-PLL6 path, `sunxi_mux_clk_setup()` unregisters a failed mux with `clk_unregister_divider()`, and the divs/composite setup paths have partial-failure cleanup gaps.
