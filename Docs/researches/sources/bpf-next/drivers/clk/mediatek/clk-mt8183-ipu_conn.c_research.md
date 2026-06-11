# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu_conn.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-ipu_conn.c`
Purpose: registers the MT8183 IPU interconnect/bus clocks, spanning several independent gate banks. Important symbols/config: separate register groups for main, APB, and AXI subdomains use mixed ops (`setclr`, `no_setclr`, `no_setclr_inv`); `ipu_conn_clks[]` covers IPU/AHB/AXI/ISP paths plus several CAB interconnect gates parented by `dsp_sel` or `dsp1_sel`. Dependencies/integration: bound to `mediatek,mt8183-ipu_conn` and depends on top-level DSP clocks. Risks/study notes: mixed gate semantics across nearby registers makes this file worth reading carefully before any refactor; names like `cab3to1_slice` are topology clues for the IPU fabric.
