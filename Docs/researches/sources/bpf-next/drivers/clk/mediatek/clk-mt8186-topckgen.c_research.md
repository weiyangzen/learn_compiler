# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-topckgen.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-topckgen.c`
Purpose: the main MT8186 top clock generator description, with extensive factor clocks, mux trees, audio composites, and MFG-mux notifier support. Important symbols/config: `top_fixed_clks` adds fixed `ulposc1`, `hd_466m_fmem_ck`, `mpll`; `top_divs` derives the SoC-wide parent namespace from PLLs and oscillators; `top_mtk_muxes[]` programs `CLK_CFG_0..15` and marks core clocks like `top_axi`, `top_scp`, `top_sspm`, `top_srck`, `top_spm`, `top_dvfsrc` critical; `top_muxes[]` builds APLL MCK mux/divider outputs; `clk_mt8186_reg_mfg_mux_notifier()` registers safe-bypass handling for `top_mfg`. Dependencies/integration: consumes PLL roots from the MT8186 apmixed driver and feeds nearly every other MT8186 clock leaf driver. Risks/study notes: this is the central rate-selection map for the SoC; notifier-based MFG bypassing and the many critical always-on paths are the two most important behaviors to understand before modification.
