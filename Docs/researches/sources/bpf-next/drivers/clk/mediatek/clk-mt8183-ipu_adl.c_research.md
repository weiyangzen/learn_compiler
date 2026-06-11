# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu_adl.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu_adl.c`
Purpose: minimal gate driver for the MT8183 IPU ADL block. Important symbols/config: one register bank at `0x204` using `no_setclr_inv` exports only `ipu_adl_cabgen`, parented by `dsp_sel`. Dependencies/integration: simple-probe compatible `mediatek,mt8183-ipu_adl`. Risks/study notes: single-clock leaf; enable polarity is inverted.
