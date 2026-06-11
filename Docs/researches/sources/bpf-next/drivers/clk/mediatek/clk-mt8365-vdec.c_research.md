# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-vdec.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-vdec.c`
- Purpose: MT8365 video-decoder gate provider.
- Key symbols/config: two inverse set/clear banks, exposing just `vdec_fvdec_ck` and `vdec_flarb1_ck`, both parented from `mm_sel`.
- Integration/deps/risks: OF-simple registration. Very small surface area; inverse gate semantics are the only nontrivial point.
