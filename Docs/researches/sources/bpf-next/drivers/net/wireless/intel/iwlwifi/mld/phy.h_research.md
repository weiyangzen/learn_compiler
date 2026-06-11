# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.h`
- Purpose: defines `struct iwl_mld_phy` and exports PHY helper APIs.
- Important layout: `fw_id` and `chandef` live inside `zeroed_on_hw_restart`, while `channel_load_by_us`, `avg_channel_load_not_by_us`, and backpointer `mld` survive restart. This split documents restart persistence expectations.
- Key helper: `iwl_mld_phy_from_mac80211()` treats `chanctx->drv_priv` as `iwl_mld_phy`.
- Integration role: channel-load fields are read by EMLSR admission logic in `mlo.c`; cleanup uses `CLEANUP_STRUCT`.
- Study notes: header comment explicitly says `avg_channel_load_not_by_us` is invalid in EMLSR, matching the reset logic in `mlo.c`.
