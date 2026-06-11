# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-key.c

Source group: `group-002816-eddc2510bcdf`
Grouped report: `Docs/researches/groups/group-002816-eddc2510bcdf_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-key.c`
- Implements the MLD/new-`SEC_KEY_CMD` key programming path: it computes station masks/flags and sends add/remove firmware key commands for pairwise, group, and management protection keys.
- `iwl_mvm_get_sec_sta_mask()` is the key routing function: AP group keys are mapped per-link to broadcast/multicast internal stations; station-mode group keys fall back to `ap_sta`; removal tolerates missing `sta` by using `keyconf->link_id`; all other cases go through `iwl_mvm_sta_fw_id_mask()`.
- `iwl_mvm_get_sec_flags()` translates mac80211 cipher/key properties into firmware flags, including multicast, cipher selection, MFP, and SPP-AMSDU. It uses `keyidx == 4/5` as the iGTK marker.
- `iwl_mvm_mld_send_key()` builds and sends `SEC_KEY_CMD` add requests, copies raw/TKIP material, and has special WEP handling: the same key is uploaded twice by toggling `IWL_SEC_KEY_FLAG_MCAST_KEY`, with rollback on second-upload failure.
- `iwl_mvm_sec_key_add()` / `_iwl_mvm_sec_key_del()` also track per-link `igtk` state in `mvmvif->link[...]`, remove superseded IGTKs, and mark `hw_key_idx` with driver-local sentinel values rather than meaningful firmware indices.
- Risks and study notes: behavior depends on fragile conventions (`keyidx`, `link_id >= 0`, `hw_key_idx` sentinels). WEP duplication, AP-vs-STA key routing, and async AP key cleanup (`iwl_mvm_sec_key_remove_ap()`) are the main edge cases to verify when studying key lifetimes.
