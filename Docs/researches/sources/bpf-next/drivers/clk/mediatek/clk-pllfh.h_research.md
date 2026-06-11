# Research: sources/bpf-next/drivers/clk/mediatek/clk-pllfh.h

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-pllfh.h`
- Purpose: data model for MediaTek PLL frequency hopping.
- Important symbols: `struct fh_pll_state`, `struct fh_pll_data`, `struct mtk_pllfh_data`, `struct fh_pll_regs`, `struct mtk_fh`, and `struct fh_operation`.
- Dependencies: base PLL type `struct mtk_clk_pll` from `clk-pll.h`.
- Integration role: platform code provides per-PLL FH metadata; `clk-pllfh.c` populates runtime register pointers and operation tables before registering a hybrid PLL/FH clock.
- Risks: `struct mtk_fh` embeds `struct mtk_clk_pll`, so layout assumptions matter for `container_of` conversions like `to_mtk_fh()`. Most fields are hardware-encoding details with no validation here.
- Study notes: treat this as a descriptor/schema header; the operational behavior lives in `clk-pllfh.c` and the FHCTL backend.
