# Research: sources/bpf-next/drivers/clk/qcom/clk-rcg.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-rcg.c`
- Implements the legacy Qualcomm NS/MD root clock generators, including banked glitch-free dynamic RCGs and special-purpose policy variants for bypass, pixel, escape, and LCC clocks.
- Core pieces are the NS/MD/prediv/MN encoding helpers, `configure_bank()` for dual-bank switching, `__clk_rcg_set_rate()`, and exported ops such as `clk_rcg_ops`, `clk_dyn_rcg_ops`, `clk_rcg_pixel_ops`, and `clk_rcg_lcc_ops`.
- Risks/study notes: many paths infer current parent/source from live registers; banked programming is subtle and depends on enabled state; special LCC handling exists to avoid a stuck glitch-free mux when software thinks the clock is off.
