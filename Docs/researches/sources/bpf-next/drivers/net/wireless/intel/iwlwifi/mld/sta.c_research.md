# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.c`
- Purpose: core station lifecycle code for peer link STAs and internal FW-only STAs, plus capability translation, duplicate/MPDU accounting setup, and link add/remove/update flows.
- Important symbols: `iwl_mld_fw_sta_id_from_link_sta()`, `iwl_mld_add_sta()/remove_sta()`, `iwl_mld_add_link_sta()/remove_link_sta()`, `iwl_mld_update_link_stas()`, `iwl_mld_add_internal_sta()` family, PPE parsing helpers, and `iwl_mld_count_mpdu_{rx,tx}()`.
- Dependencies/integration: uses mac80211 link/STA structures, FW STA config/remove commands, TXQ allocation/removal, BAID/key/TLC subsystems, MLO link activation, and recovery-aware ID persistence through `mld->fw_id_to_link_sta`.
- Risks: many paths are restart-sensitive and rely on RCU/link-id invariants; `iwl_mld_send_sta_cmd()` does version-specific struct reinterpretation and field relocation; PPE parsing and nominal-padding fallback are standards-heavy and easy to regress.
- Study notes: separate the file mentally into four blocks: STA config capability packing, external STA lifecycle, internal STA lifecycle, and MPDU/TPT counters. `iwl_mld_update_link_stas()` is the best summary of cross-subsystem coordination.
