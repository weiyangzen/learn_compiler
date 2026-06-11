# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.c`
- Purpose: RF-table programming and cross-PHY power enable/powerdown support for dual-MAC/dual-PHY cases.
- Important symbols/config: `rtl92d_phy_enable_anotherphy`, `rtl92d_phy_powerdown_anotherphy`, and `rtl92d_phy_rf6052_config`; logic chooses whether to load `radioa` or `radiob` tables, sometimes via DBI writes into the “other” PHY.
- Dependencies: BB/RF register access helpers from PHY/common code, register definitions from shared rtl8192d headers, and local table-loading API from `phy.c`.
- Integration role: `rtl92d_phy_rf_config` in `phy.c` delegates here for RF6052 initialization; this file is the RF-side companion to PHY bring-up.
- Risks: correctness depends on subtle remapping of `rfpath`, temporary flag mutation in `rtlhal`, and powerdown decisions based on peer MAC state; mistakes here could program the wrong path or power off an active RF chain.
- Study notes: the key branch is dual-MAC/dual-PHY startup, where interface 0 may initialize radio B and interface 1 may initialize radio A through DBI instead of native access.
