# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-img.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-img.c`
Purpose: simple gate driver for MT8167 image subsystem clocks. Important symbols/config: `img_cg_regs` uses normal set/clr/status offsets; `img_clks[]` defines six gates for SMI/LARB, camera, sensor, and VENC-related image clocks, mostly parented by `smi_mm` or `cam_mm`. Dependencies/integration: registered through `mtk_clk_simple_probe` for compatible `mediatek,mt8167-imgsys`; it depends on the MT8167 top driver to define `smi_mm` and `cam_mm`. Risks/study notes: this file contributes only gate control, so any rate debugging must be followed upstream into top-level mux parents.
