# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712.c`
Main MT2712 clock-tree driver: huge fixed-clock/factor/mux/divider/gate descriptions plus infra/peri/mcu descriptors and reset banks, all wired through `mtk_clk_simple_probe()`. Important symbols are `top_fixed_clks`, `top_divs`, `top_muxes`, `mcu_muxes`, `top_adj_divs`, `top_clks`, `infra_clks`, `peri_clks`, and the `mtk_clk_desc` instances; study focus is on the breadth of parent arrays, many external signal names (`clkfpc`, `clkaud_ext_i_*`, `clki2si*_mck_i`), and the descriptor-centric architecture that pushes most policy into data tables.
