# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-wpe.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-wpe.c`
- Purpose: MT8195 Warp Engine clock provider for the main WPE wrapper plus separate `wpesys_vpp0` and `wpesys_vpp1` subdomains.
- Key symbols/config: three no-setclr inverse gate banks (`wpe_cg_regs`, `wpe_vpp0_cg_regs`, `wpe_vpp1_cg_regs`), three clock arrays, and OF match data selecting among them.
- Integration/deps/risks: uses `mtk_clk_simple_probe`; parents are `top_wpe_vpp` for wrapper clocks and `top_img` for processing subclocks. A notable study point is `wpe_vpp1_clks[]`, whose first block uses `GATE_WPE_VPP0`; that may reflect shared register layout or a copy/paste hazard.
