# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mdp.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mdp.c`
Purpose: leaf gate driver for the MT8186 multimedia data path block. Important symbols/config: `mdp0_cg_regs` and `mdp2_cg_regs` define gates for RDMA, TDSHP, async image relays, DISP RDMA/WDMA, HMS, SMI, APB bus, WROT, RSZ, HDR, mutex, AAL, color, and relay async paths; all parents are `top_mdp`. Dependencies/integration: bound through `mediatek,mt8186-mdpsys`. Risks/study notes: relay/async gate names are useful when tracing display-to-image pipeline crossings, but rate control still lives in topckgen.
