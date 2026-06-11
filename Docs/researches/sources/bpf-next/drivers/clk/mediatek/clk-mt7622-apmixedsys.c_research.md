# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622-apmixedsys.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-apmixedsys.c`
- Purpose: MT7622 PLL/root clock driver for `apmixedsys`, including a critical gate for main core enable.
- Important symbols/config: `plls[]` use `PLL_xtal`/`PLL` with `parent_name = "clkxtal"`; `apmixed_clks[]` defines `main_core_en` as critical using `mtk_clk_gate_ops_no_setclr_inv`.
- Dependencies/integration: Probe maps registers, allocates clk data with `mtk_devm_alloc_clk_data`, registers PLLs and gates, then publishes the OF provider.
- Risks: Cleanup assumes helper functions set driver data; no explicit `mtk_free_clk_data()` because devm allocation is used. The critical main-core gate means a wrong polarity here is catastrophic.
- Study notes: Clean example of newer MTK style using devm clock-data allocation and explicit unregister paths.
