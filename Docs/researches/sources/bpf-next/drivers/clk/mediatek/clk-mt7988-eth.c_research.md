# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7988-eth.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-eth.c`
- Purpose: MT7988 Ethernet-family provider covering `ethsys`, two SGMII domains, and `ethwarp`, with reset support for the warp block.
- Important symbols/config: `ethdma_clks[]` gates XGP/FE/ESW/crypto paths; `sgmii0_clks[]` and `sgmii1_clks[]` are minimal TX/RX gates; `ethwarp_clks[]` exposes three WOCPU gates; `ethwarp_rst_desc` maps `MT7988_ETHWARP_RST_SWITCH`.
- Dependencies/integration: One driver serves four compatibles via per-node `mtk_clk_desc` data and `mtk_clk_simple_probe`.
- Risks: Parent clocks mix raw `top_xtal` with selected top-level clocks like `netsys_2x_sel` and `eip197_sel`; if topckgen naming changes, this file breaks at runtime. Reset coverage is only for `ethwarp`.
- Study notes: Unlike older MT76xx ETH drivers, this one models multiple Ethernet-adjacent blocks, not just FE/SGMII.
