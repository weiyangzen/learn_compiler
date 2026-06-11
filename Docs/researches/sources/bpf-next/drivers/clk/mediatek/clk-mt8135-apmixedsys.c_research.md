# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8135-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8135-apmixedsys.c`
Purpose: implements MT8135 PLL registration for the `apmixedsys` block. Important symbols/config: the `PLL(...)` macro fills `mtk_pll_data` including `CON0_MT8135_RST_BAR`, `MT8135_PLL_FMAX`, and per-PLL PCW/powerdown fields for `armpll1/2`, `mainpll`, `univpll`, `mmpll`, `msdcpll`, `tvdpll`, `lvdspll`, `audpll`, `vdecpll`; probe allocates a `clk_hw_onecell_data`, registers PLLs, then adds the DT provider. Dependencies/integration: depends on `clk-pll.h`/`clk-mtk.h` helpers and DT IDs from `mt8135-clk.h`; it is the root provider for many parent names used by the non-apmixed MT8135 clock file. Risks/study notes: cleanup paths are explicit and conventional; `vdecpll`’s `pd_reg` field reuses `0x2b0`, which is worth cross-checking against hardware docs because it differs from the PLL base block.
