# Research: sources/bpf-next/drivers/net/phy/aquantia/Kconfig

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/Kconfig`
- Purpose: single feature gate for Aquantia PHY support.
- Important configuration: `AQUANTIA_PHY` is a `tristate`, selects `CRC_ITU_T`, and covers AQ1202/AQ2104/AQR105/AQR405 per the help text.
- Integration/risk notes: the subtree actually supports many more IDs in `aquantia_main.c` than the help text mentions, so the help is not exhaustive. `CRC_ITU_T` is selected because firmware loading computes mailbox/image CRCs.
