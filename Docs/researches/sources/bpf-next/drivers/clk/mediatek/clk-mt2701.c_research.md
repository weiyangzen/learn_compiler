# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701.c`
Main MT2701 clock-tree definition: fixed clocks, factor clocks, top-level muxes/dividers/gates, infra/peri gate sets, early CPU mux registration, reset-controller descriptors, PLL metadata, and multi-compatible probe dispatch. Important symbols include `top_fixed_clks`, `top_fixed_divs`, `top_muxes`, `cpu_muxes`, `apmixed_plls`, `mtk_topckgen_init()`, `mtk_infrasys_init_early()`, and `mtk_pericfg_init()`; major study notes are the huge parent-name graph across subsystems, the early infra provider pattern with `ERR_PTR(-EPROBE_DEFER)` placeholders, and visible quirks worth checking against hardware docs such as reused parent arrays and swapped-looking SPI mux names.
