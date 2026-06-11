# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7986-eth.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-eth.c`
- Purpose: MT7986 Ethernet/SGMII gate provider.
- Important symbols/config: `eth_clks[]` includes FE, GP1/GP2, and two WED/WOCPU gates; separate `sgmii0_clks[]` and `sgmii1_clks[]` use `top_xtal` as parent for all visible lanes.
- Dependencies/integration: Simple descriptors per compatible string; no reset support in this file.
- Risks: Parent names end in `_sel` here (`netsys_2x_sel`, `netsys_mcu_sel`) unlike some other generations that gate post-factor names; cross-file confusion is easy.
- Study notes: Small, clean consumer of the topckgen naming scheme.
