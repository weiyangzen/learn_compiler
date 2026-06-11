# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6797.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797.c`
- Purpose: MT6797 main clock driver combining topckgen, infrasys, and apmixedsys in one file, plus early infracfg provider setup.
- Important symbols/config: `top_fixed_divs`, extensive parent arrays, `top_muxes`, `infra_clks`, `infra_fixed_divs`, `plls`; early infra registration is handled by `CLK_OF_DECLARE_DRIVER(mtk_infra, ...)` with a persistent `infra_clk_data` and placeholder `ERR_PTR(-EPROBE_DEFER)` entries.
- Dependencies/integration: Uses OF match dispatch in `clk_mt6797_probe()` to select `mtk_topckgen_init`, `mtk_infrasys_init`, or `mtk_apmixedsys_init`. Relies heavily on common MTK helpers and `dt-bindings/clock/mt6797-clk.h`.
- Risks: The early/late infracfg dual registration path is subtle; mishandling `infra_clk_data` or provider replacement could break early boot consumers. Some critical clocks are explicitly flagged, but `mtk_topckgen_init()` does not check registration return values.
- Study notes: This is the most structurally interesting file in the set because it mixes early boot provider declaration with normal platform probing.
