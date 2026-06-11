# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-sta.c

Source group: `group-002816-eddc2510bcdf`
Grouped report: `Docs/researches/groups/group-002816-eddc2510bcdf_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-sta.c`
- Owns MLD station and internal-station management: firmware STA config/remove commands, per-link STA-ID allocation, internal broadcast/multicast/sniffer/aux station setup, queue binding, and peer-station add/update/remove flows.
- `iwl_mvm_sta_fw_id_mask()` currently returns only `BIT(deflink.sta_id)` and ignores `filter_link_id`; within this visible code that means MLD station masking is effectively single-ID based, which is notable because other code passes link selectors expecting link-aware behavior.
- Internal-station helpers (`iwl_mvm_mld_add_int_sta*()`, `...rm_int_sta()`) allocate driver slots, send STA/AUX commands, enable TVQM queues, and handle removal ordering. Specialized wrappers build broadcast, multicast, sniffer, and aux stations tied to per-link `fw_link_id`.
- Peer station setup is split into per-link allocation (`iwl_mvm_mld_alloc_sta_link()`), firmware configuration (`iwl_mvm_mld_cfg_sta()`), and top-level lifecycle (`iwl_mvm_mld_add_sta()`, `...update_sta()`, `...rm_sta()`). `iwl_mvm_mld_cfg_sta()` populates association, NSS/SMPS, AMPDU, UAPSD, HE packet-extension, HTC, and ACK-enable fields from mac80211 link state.
- The file also manages RCU-visible maps (`fw_id_to_mac_id`, `fw_id_to_link_sta`), restart restoration (`iwl_mvm_alloc_sta_after_restart()`), and host-side TX gating for AP/CSA flows (`iwl_mvm_mld_sta_modify_disable_tx*()`).
- Risks and study notes: there are many assumptions about valid links and firmware link IDs, mostly enforced with `WARN_ON`. Queue teardown and station removal ordering are subtle, restart reconfiguration is multi-step, and the current STA-mask behavior is worth checking against the rest of the MLD key/flush code when studying multi-link correctness.
