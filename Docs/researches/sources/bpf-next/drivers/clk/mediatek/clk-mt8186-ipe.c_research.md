# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-ipe.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-ipe.c`
Purpose: registers MT8186 image-processing-engine leaf clocks. Important symbols/config: one set/clr/status bank exports larb19/20, SMI subcommon, FD, FE, RSC, DPE, and a GALS link; most parents are `top_ipe`, while `ipe_gals_ipe` is parented by `top_img1`. Dependencies/integration: simple-probe compatible `mediatek,mt8186-ipesys`. Risks/study notes: the mixed parent on the GALS clock signals a fabric crossing between IPE and IMG domains.
