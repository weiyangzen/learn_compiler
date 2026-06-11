# Research: sources/bpf-next/drivers/clk/mediatek/clk-pll.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-pll.c`
- Purpose: MediaTek PLL implementation: rate calculation, prepare/unprepare sequencing, optional tuner control, and bulk registration/unregistration.
- Important symbols: rate helpers `__mtk_pll_recalc_rate()`, `mtk_pll_calc_values()`, `mtk_pll_set_rate_regs()`; ops tables `mtk_pll_ops` and `mtk_pll_fenc_clr_set_ops`; registration helpers `mtk_clk_register_pll*()`.
- Dependencies: raw MMIO via `readl`/`writel`, delay helpers, `struct mtk_pll_data` from `clk-pll.h`, and Linux CCF PLL callbacks.
- Integration role: per-SoC tables describe register layout and limits; this file builds a `clk_hw` around that layout and exposes standard CCF rate/prepare behavior.
- Risks: `mtk_clk_register_plls()` maps one base with `of_iomap()` and only unmaps on error or bulk-unregister, so lifetime is intentionally tied to clock objects rather than device-managed resources. Rate math depends on correct `pcwbits`, `pcwibits`, `div_table`, and post-divider encoding; descriptor mistakes become silent frequency errors.
- Study notes: `mtk_pll_calc_values()` and `__mtk_pll_recalc_rate()` are the core math; `mtk_pll_prepare()` shows the required power/iso/reset/tuner ordering for these PLLs.
