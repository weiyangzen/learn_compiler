# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.h

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.h`
- Purpose: public station-management interface and data-model definition for the MVM driver.
- Important symbols/configuration: `struct iwl_mvm_sta` is the central per-station state object; `struct iwl_mvm_tid_data` tracks sequence numbers, queue ownership, and BA state; `enum iwl_mvm_agg_state` defines the TX aggregation state machine; `struct iwl_mvm_int_sta` models firmware-only stations; `struct iwl_mvm_sta_state_ops` abstracts non-MLD vs MLD station-state callbacks.
- Dependencies: includes `mac80211`, `iwl-trans.h`, `fw-api.h`, and `rs.h`; comments explicitly document locking and lifecycle expectations that the `.c` side relies on.
- Integration role: this header is the contract between station logic and the rest of MVM. Other subsystems consume declarations for queue setup, aggregation, power-save updates, internal stations, broadcast/multicast handling, and MLD-specialized variants.
- Risks: the structure is concurrency-sensitive; comments say `tid_data` is touched from softirq and sleepable contexts, so the embedded spinlock is fundamental. The same struct also mixes legacy single-link and MLO/link-array state, increasing mental load.
- Study notes: the DOC blocks are unusually valuable here. They explain DQA queueing, FW station-table semantics, locking, restart behavior, AP powersave, and why `fw_id_to_mac_id[]` can legally contain `ERR_PTR` values.
