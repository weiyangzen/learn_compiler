# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.c`
- Purpose: CCU driver shared by H3 and H5 main CCUs, with variant-specific DRAM/reset/export differences.
- Important symbols/configuration: two periph PLLs, `ahb2_clk`, broken-H3 `dram` modeled as fixed factor vs H5 muxed DRAM clock, many bus/module clocks, `sun8i_h3_hw_clks` and `sun50i_h5_hw_clks`, plus CPU PLL/mux notifiers.
- Dependencies: broad sunxi-ng helper set including SDM; header `ccu-sun8i-h3.h`; DT match data selects H3 vs H5 descriptor.
- Integration role: probe only forces Audio-1x divider, then registers the matched descriptor and installs CPU PLL/mux notifiers for safe rate changes.
- Risks: H3/H5 share most declarations but diverge in exported clock tables and reset maps; H3 DRAM is intentionally nonprogrammable due to broken hardware; reset maps differ subtly, including H5-specific `SCR1`.
- Study notes: this file is a useful pattern for handling close SoC relatives by reusing almost all clock declarations while swapping onecell/reset descriptors.
