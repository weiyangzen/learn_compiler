# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-apmixedsys.c`
Purpose: registers MT8167 PLLs plus one post-PLL divider in the apmixed block. Important symbols/config: `PLL_B` supports optional divider tables; `mmpll_div_table` constrains MMPLL output frequencies; `plls[]` covers `armpll`, `mainpll`, `univpll`, `mmpll`, `apll1/2`, `tvdpll`, `lvdspll`; `adj_divs[]` adds `hdmi_ref` as a power-of-two divider off `tvdpll`; probe maps the MMIO resource, allocates clock data, registers PLLs then dividers, and adds the provider. Dependencies/integration: relies on `mtk_clk_register_plls()` and `mtk_clk_register_dividers()` with a spinlock; built in via `builtin_platform_driver`, so it is intended for early/always-present SoC bring-up. Risks/study notes: there is no explicit remove path because the driver is built-in; the `hdmi_ref` divider is the only non-PLL clock here and is a likely point to inspect when tracing HDMI rate programming.
