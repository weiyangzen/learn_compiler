# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-venc.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-venc.c`
- Purpose: MT8196 video-encoder clock provider for `vencsys`, `vencsys-c1`, and `vencsys-c2`.
- Key symbols/config: multiple gate/HWV banks, mixed inverse and non-inverse ops, `need_runtime_pm = true`, and a few special flags such as `CLK_IGNORE_UNUSED` on some XPC-control gates.
- Integration/deps/risks: OF-selected `mtk_clk_simple_probe`; parents are mainly `venc`. This file is best read as three closely related instances with slightly different leaf sets and gate semantics, so copy-drift is the main maintenance risk.
