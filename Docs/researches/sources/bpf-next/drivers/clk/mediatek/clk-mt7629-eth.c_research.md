# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7629-eth.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629-eth.c`
- Purpose: MT7629 Ethernet/SGMII clock provider with separate init callbacks instead of a static descriptor.
- Important symbols/config: `eth_clks[]`; `sgmii_clks[2][4]` for two SGMII instances; `clk_mt7629_ethsys_init()` registers resets, while `clk_mt7629_sgmiisys_init()` uses a static `id++` to choose the SGMII gate table.
- Dependencies/integration: Dispatch happens through function pointers stored in `of_match_clk_mt7629_eth[]`; uses `builtin_platform_driver`.
- Risks: The static `id` in `clk_mt7629_sgmiisys_init()` makes behavior probe-order dependent. If platform devices probe in unexpected order or are reprobed, the wrong clock names/table can be assigned.
- Study notes: This is the clearest visible probe-order hazard in the set.
