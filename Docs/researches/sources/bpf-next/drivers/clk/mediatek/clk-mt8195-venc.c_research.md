# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-venc.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-venc.c`
- Purpose: MT8195 video encoder clock provider for two encoder instances: `vencsys` and `vencsys_core1`.
- Key symbols/config: one inverse set/clear gate bank (`venc_cg_regs`), shared `GATE_VENC` macro, separate `venc_clks[]` and `venc_core1_clks[]`, and OF match data selecting `venc_desc` vs `venc_core1_desc`.
- Integration/deps/risks: uses `mtk_clk_simple_probe` and OF compatibles instead of platform IDs. The main correctness point is that both instances reuse the same bit layout but expose different DT clock IDs/names.
