# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.h`
Purpose: local ID header for F1C100s clock exports. Important symbols/config: enumerates PLL derivatives including `CLK_PLL_VIDEO_2X`, core bus clocks, then defines `CLK_NUMBER` as `(CLK_IR + 1)`. Dependencies/integration: maps directly onto `suniv_hw_clks` in the driver. Risks/study notes: comments emphasize that nearly all bus, DRAM, and module clocks are exported, so the namespace is broader than the small numeric prefix suggests.
