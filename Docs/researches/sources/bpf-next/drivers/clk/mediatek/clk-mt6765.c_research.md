# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765.c`
Main MT6765 clock driver: defines fixed/factor clocks, dozens of muxes and top/apmixed/infra gates, PLL metadata, and three probe paths selected by compatible (`apmixedsys`, `topckgen`, `infracfg`). Important symbols are the global MMIO bases `cksys_base`/`apmixed_base`, `top_muxes`, `top_clks`, `ifr_clks`, `plls[]`, and the post-registration hardware writes to `AP_PLL_CON3`, `PLLON_CON*`, and `CLK_SCP_CFG_*`; major risks are global singleton state, direct side-effect register programming in probe, and strong dependence on exact probe order and SoC-wide register semantics.
