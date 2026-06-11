# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vpp0.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vpp0.c`
Purpose: VPP0 video-processing-pipe gate provider. Important symbols: three gate banks, mostly `top_vpp` parents with warp-related outputs on `top_wpe_vpp`, and a large list of GALS/SMI/MDP interconnect clocks. Dependencies/integration: platform-ID matched as `clk-mt8188-vpp0`, uses pdev probe/remove helpers. Risks/study notes: this block spans processing and interconnect glue, so gating errors may look like path stalls rather than module-local failures.
