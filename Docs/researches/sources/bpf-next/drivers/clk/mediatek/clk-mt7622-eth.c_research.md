# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622-eth.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-eth.c`
- Purpose: MT7622 Ethernet and SGMII gate/reset driver.
- Important symbols/config: Separate gate arrays for `ethsys` and `sgmiisys`; `clk_rst_desc` provides a simple reset bank at `0x34`.
- Dependencies/integration: Compatible string selects either `eth_desc` or `sgmii_desc` through `mtk_clk_simple_probe`; parents include `eth_sel`, `eth_500m`, `txclk_src_pre`, and USB-derived SGMII clocks.
- Risks: Shared reset description only attaches to `eth_desc`, not `sgmii_desc`; consumers must bind the right compatible for reset access.
- Study notes: Shows the common MTK pattern of one driver serving multiple related clock domains via multiple `of_match` entries.
