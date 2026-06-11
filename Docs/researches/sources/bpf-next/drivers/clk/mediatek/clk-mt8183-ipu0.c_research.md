# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu0.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu0.c`
Purpose: gate-only driver for the first MT8183 IPU core. Important symbols/config: `ipu_core0_clks[]` exposes JTAG, AXI, and IPU functional gates from one register bank, all parented by `dsp_sel`. Dependencies/integration: registered by `mtk_clk_simple_probe` via compatible `mediatek,mt8183-ipu_core0`; it depends on top-level DSP source selection. Risks/study notes: the parent `dsp_sel` is shared with other IPU/DSP paths, so frequency changes can affect multiple blocks.
