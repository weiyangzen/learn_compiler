# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdec.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdec.c`
- Purpose: MT8196 video-decoder clock provider for two hardware views: `vdecsys` and `vdecsys-soc`.
- Key symbols/config: several gate/hwv register pairs, heavy use of `mtk_clk_gate_hwv_ops_setclr_inv`, two descriptors (`vde2_mcd`, `vde1_mcd`), and `need_runtime_pm = true`.
- Integration/deps/risks: OF-selected via compatible and registered with `mtk_clk_simple_probe`. Mixed normal/HWV/inverse semantics, plus special `CLK_IGNORE_UNUSED` larb gates and the external parent `ck_tck_26m_mx9_ck`, make this a higher-risk leaf driver.
