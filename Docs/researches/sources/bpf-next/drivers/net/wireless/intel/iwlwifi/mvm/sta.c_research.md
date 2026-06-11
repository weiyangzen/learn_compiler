# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.c`
- Purpose: core station-management implementation for `iwlwifi/mvm`: add/update/remove stations in firmware, allocate/free TX queues, manage RX/TX BA aggregation, install/remove keys, handle AP power-save interactions, and create internal stations (aux/sniffer/broadcast/multicast).
- Important symbols: `iwl_mvm_sta_send_to_fw()` builds `ADD_STA`; `iwl_mvm_find_free_sta_id()` manages FW station-table slots; `iwl_mvm_sta_alloc_queue()` / `iwl_mvm_tvqm_enable_txq()` split legacy DQA vs new TX API paths; `iwl_mvm_sta_rx_agg()` and `iwl_mvm_sta_tx_agg*()` manage BA sessions; `iwl_mvm_set_sta_key()` / `iwl_mvm_remove_sta_key()` program crypto state; `tid_to_mac80211_ac[]` is the visible TID→AC policy.
- Dependencies: heavy use of `mac80211` station/link state, firmware capability checks (`fw_has_api`, `fw_has_capa`, command version lookups), transport queue primitives (`iwl_trans_txq_*`), and kernel concurrency primitives (`mutex`, RCU, spinlocks, timers, workqueues).
- Integration role: this is the glue between mac80211 station lifecycle callbacks and firmware station/queue state. It also exposes shared services used by other mvm areas, e.g. TDLS teardown safety, CSA/client-absent TX disable, time-event ROC cleanup, and thermal TX protection via per-station flags.
- Risks: the file carries two major compatibility matrices at once: old/new station API, old/new TX API, and old/new RX BA handling. State is split across FW, `mvm->queue_info`, per-station `tid_data`, and RCU maps, so failures can produce subtle desyncs. Internal stations occupy `fw_id_to_mac_id[]` with `ERR_PTR(-EINVAL)`, so all readers must tolerate non-NULL error pointers.
- Study notes: read along the lifecycle edges: `iwl_mvm_add_sta()` → `iwl_mvm_sta_init()` → `iwl_mvm_sta_send_to_fw()`, then `iwl_mvm_rm_sta()`. For queue logic, compare legacy DQA helpers (`iwl_mvm_inactivity_check()`, queue sharing/unsharing) with TVQM-only paths. For RX agg, note the switch from `ADD_STA`-based BAID allocation to `RX_BAID_ALLOCATION_CONFIG_CMD`.
