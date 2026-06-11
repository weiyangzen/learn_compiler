# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo1.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo1.c`
- Purpose: MT8195 VDO1 gate driver for a second video-output path, covering MDP RDMA, VPP merge, HDR frontend/backend, DPI/DPINTF, and HDMI-related output gating.
- Key symbols/config: five gate-reg groups (`vdo1_0`..`vdo1_4`), multiple gate ops including `mtk_clk_gate_ops_no_setclr_inv` for the `0x400` bank, and `CLK_SET_RATE_PARENT` on `CLK_VDO1_DPINTF`.
- Integration/deps/risks: registered by platform device ID with `mtk_clk_pdev_probe`; parents span `top_vpp`, `top_dp`, `clk26m`, and `hdmi_txpll`. Study the unusual `vdo1_4` bank and mixed parent domains carefully; that is where hardware-specific behavior is concentrated.
