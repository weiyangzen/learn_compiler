# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-vdecsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-vdecsys.c`
Purpose: MT8173 video decoder gate driver. Important symbols/config: `GATE_VDEC` hardcodes shift 0 and uses inverted set/clear operations; two gate banks expose `vdec_cken` from `vdec_sel` and `vdec_larb_cken` from `mm_sel`; `GATE_DUMMY` reserves the dummy clock ID. Dependencies/integration: bound by `mediatek,mt8173-vdecsys` and depends on the top/MM clock hierarchy. Risks/study notes: polarity is inverted, so enable semantics differ from ordinary `setclr` blocks.
