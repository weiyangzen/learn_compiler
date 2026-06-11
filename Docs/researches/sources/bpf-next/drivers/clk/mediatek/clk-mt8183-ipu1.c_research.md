# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu1.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu1.c`
Purpose: mirror of the IPU0 driver for the second MT8183 IPU core. Important symbols/config: `ipu_core1_clks[]` exports JTAG, AXI, and IPU gates using the same register layout/polarity as IPU0, parented by `dsp_sel`. Dependencies/integration: bound through `mediatek,mt8183-ipu_core1`. Risks/study notes: effectively a duplicated leaf-gate file; differences from IPU0 would likely indicate a bug.
