# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7988-xfipll.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-xfipll.c`
Purpose: registers the MT7988 XFI PLL clock and applies a required analog workaround before normal clock registration. Important symbols/config: `XFI_PLL_ANA_GLB8` and `RG_XFI_PLL_ANA_SWWA` encode the software workaround; `xfipll_divs` synthesizes `xfipll_pll` from `top_xtal` with factor `125/32`; `xfipll_clks` gates it via bit 31 using `mtk_clk_gate_ops_no_setclr_inv`; `clk_mt7988_xfipll_probe()` does `of_iomap()`, `writel()`, `iounmap()`, then `mtk_clk_simple_probe()`. Dependencies/integration: depends on the top crystal provider and on the common MediaTek gate/factor helpers; exported through compatible `mediatek,mt7988-xfi-pll`. Risks/study notes: the workaround is hard-coded and unconditional, so board-specific variation would have to be handled elsewhere; failure to map the register block aborts probe.
