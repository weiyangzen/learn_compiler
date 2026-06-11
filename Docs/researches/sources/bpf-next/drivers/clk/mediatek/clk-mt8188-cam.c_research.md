# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-cam.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-cam.c`
Purpose: MT8188 camera clock gate provider for main camsys plus `rawa/rawb/yuva/yuvb` subdomains. Important symbols: shared `cam_cg_regs`, `GATE_CAM`, per-domain `mtk_gate` arrays, and `cam_sys_rst_desc` using a simple reset bank at `0xA0` for SMI larbs. Dependencies/integration: binds DT compatibles like `mediatek,mt8188-camsys*`, consumes parent `top_cam`, and relies on `mtk_clk_simple_probe/remove` plus MediaTek common clock helpers. Risks/study notes: correctness is almost entirely in bit/offset tables and compatible-to-desc mapping; reset support exists only on raw/yuv blocks, not main camsys.
