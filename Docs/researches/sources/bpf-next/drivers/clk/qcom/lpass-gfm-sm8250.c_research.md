# Research: sources/bpf-next/drivers/clk/qcom/lpass-gfm-sm8250.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpass-gfm-sm8250.c`
- Purpose: glitch-free mux driver for SM8250 LPASS AONCC/AUDIOCC, exposing several parent-selectable codec master-clock/NPL muxes.
- Important symbols: `struct clk_gfm` wraps a simple bit-controlled mux register; `clk_gfm_get_parent()`/`clk_gfm_set_parent()` operate directly on MMIO; `aoncc_data` and `audiocc_data` select which mux objects and onecell table belong to each compatible.
- Dependencies: uses plain clk-provider APIs plus runtime PM/PM clocks to keep LPASS core clocks on while accessing the mux registers; no QCOM CC descriptor framework here.
- Integration role: probe picks the match-specific mux set, maps the register region, enables runtime PM and PM clocks from DT (`of_pm_clk_add_clks()`), patches each `clk_gfm` instance with the mapped base plus its offset, registers the mux clocks, and publishes a onecell provider.
- Risks: all muxes are 1-bit selectors but several instances share the same `mux_reg`; correctness depends on each consumer treating the output as a simple two-parent mux. The direct readl/writel path has no locking, so concurrent parent changes would serialize only via the clk framework.
- Study notes: this is a thin mux driver sitting on top of already-defined parent clocks, unlike the larger CC drivers that synthesize those parents locally.
