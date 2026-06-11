# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.c`
- Purpose: rtl8192ce dynamic-mechanism logic in this subset is limited to dynamic TX power selection.
- Important symbols: `rtl92ce_dm_dynamic_txpower()` computes `dynamic_txhighpower_lvl` from link state and undecorated signal power (`undec_sm_pwdb` / `entry_min_undec_sm_pwdb`) using thresholds from `dm.h`, and triggers `rtl92c_phy_set_txpower_level()` when the level changes.
- Dependencies: `rtl_priv->dm`, `rtl_mac->link_state/opmode`, and common PHY power programming.
- Integration role: chip-specific hook exposed through `rtl_hal_ops.dm_dynamic_txpower`; feeds scan/BT/regulatory-aware TX power programming in `rf.c`.
- Risks: only three effective states are used here despite five symbolic levels; comments/log strings still reference older 8192S naming; behavior depends on external maintenance of RSSI metrics not visible in this subset.
- Study notes: pair with `_rtl92c_get_txpower_writeval_by_regulatory()` in `rf.c`, which consumes `dynamic_txhighpower_lvl`.
