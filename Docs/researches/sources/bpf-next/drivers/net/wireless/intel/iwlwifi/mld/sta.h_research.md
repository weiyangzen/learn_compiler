# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.h`
- Purpose: public station data structures and helpers for MLD/link STA state and internal STA management.
- Important symbols: `struct iwl_mld_link_sta`, `struct iwl_mld_sta`, duplicate tracking `struct iwl_mld_rxq_dup_data`, per-queue MPDU counters, `iwl_mld_int_sta`, dereference/iteration helpers, and cleanup helpers tied to embedded `drv_priv`.
- Integration role: this is the ownership map between mac80211 objects and driver-private STA/link state, including restart-persistent pieces like FW IDs and PN storage.
- Risks: comments distinguish non-MLO vs MLO pointer conventions (`deflink` vs `link[]`), which matter for cleanup and test code; misuse outside wiphy/RCU expectations will race.
- Study notes: the `struct_group(zeroed_on_hw_restart, ...)` split is key to understanding recovery behavior.
