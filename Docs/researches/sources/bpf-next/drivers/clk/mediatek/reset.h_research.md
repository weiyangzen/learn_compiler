# Research: sources/bpf-next/drivers/clk/mediatek/reset.h

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/reset.h`
- Purpose: reset-controller descriptor definitions and MediaTek reset register constants.
- Important symbols: `RST_NR_PER_BANK`, `enum mtk_reset_version`, `struct mtk_clk_rst_desc`, `struct mtk_clk_rst_data`, and exported registration prototype.
- Dependencies: Linux reset-controller API and `regmap`-backed runtime struct use.
- Integration role: SoC-specific clock/reset drivers describe bank offsets and optional logical-index remapping through `mtk_clk_rst_desc`.
- Risks: `rst_bank_ofs`/`rst_idx_map` are mutable pointer types (`u16 *`), not `const`, even though the description is conceptually static; callers must keep backing storage alive.
- Study notes: this header is simple but explains the two supported hardware reset models and how logical DT indices can be remapped.
