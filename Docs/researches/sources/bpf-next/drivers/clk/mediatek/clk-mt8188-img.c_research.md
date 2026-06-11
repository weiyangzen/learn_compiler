# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-img.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-img.c`
Purpose: image subsystem gate driver for main imgsys plus WPE and DIP subblocks. Important symbols: `imgsys_cg_regs`, `GATE_IMGSYS`, per-block clock arrays, and `img_sys_rst_desc` using a simple reset bank at `0xC`. Dependencies/integration: DT compatibles `mediatek,mt8188-imgsys*`, common parent `top_img`, generic probe/remove. Risks/study notes: reset descriptor is reused across WPE/DIP subblocks, so incorrect reuse or DT binding selection would affect multiple leaf domains.
