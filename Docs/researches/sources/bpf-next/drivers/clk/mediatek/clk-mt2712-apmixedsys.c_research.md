# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-apmixedsys.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-apmixedsys.c`
MT2712 PLL provider describing `mainpll`, `univpll`, APLLs, LVDS PLLs, CPU PLLs, and others using `mtk_pll_data` plus some per-PLL division tables. It integrates by allocating onecell data, calling `mtk_clk_register_plls()`, and publishing an OF provider; notable risk is that `clk_mt2712_apmixed_remove()` fetches `platform_get_drvdata()` but probe never stores `clk_data`, so removal appears to depend on missing driver data.
