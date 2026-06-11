# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo0.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo0.c`
- Purpose: MT8195 VDO0 clock gate provider for display/output blocks such as OVL, COLOR, DSI, DSC, DP interface, and SMI-side async/monitor logic.
- Key symbols/config: three `mtk_gate_regs` banks (`vdo0_0/1/2_cg_regs`), `GATE_VDO0_*` macros, `vdo0_clks[]`, and `vdo0_desc`; most parents are `top_vpp`, while DSI/DP leaf clocks use `top_dsi_occ`/`top_edp`, with `CLK_SET_RATE_PARENT` on `CLK_VDO0_DP_INTF0_DP_INTF`.
- Integration/deps/risks: platform-ID driven via `mtk_clk_pdev_probe`; depends on `clk-gate.h`, `clk-mtk.h`, and MT8195 DT clock IDs. Main risk is register/bit or parent-name mismatch, especially because this driver mixes three register banks and special parent-rate propagation for DP.
