# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mac-ctxt.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mac-ctxt.c`
- Purpose: manages MAC context allocation and firmware upload for VIFs, beacon template generation, QoS/basic-rate/protection setup, TSF/MAC ID assignment, and several MAC-related firmware notifications.
- Important symbols:
  - Resource assignment: `iwl_mvm_mac_ctxt_init()`, `iwl_mvm_mac_ctxt_recalc_tsf_id()`, iterator helpers for MAC/TSF sharing policy.
  - Context senders: `iwl_mvm_mac_ctxt_add()`, `iwl_mvm_mac_ctxt_changed()`, `iwl_mvm_mac_ctxt_remove()`, with per-type builders for STA/AP/GO/IBSS/monitor/P2P device.
  - Beacon handling: `iwl_mvm_mac_ctxt_beacon_changed()`, `iwl_mvm_mac_ctxt_send_beacon_v6/v7/v9()`, `iwl_mvm_mac_ctxt_set_tim()`, `iwl_mvm_mac_ctxt_set_tx()`.
  - Common parameter helpers: `iwl_mvm_set_fw_basic_rates()`, `iwl_mvm_set_fw_protection_flags()`, `iwl_mvm_set_fw_qos_params()`, `iwl_mvm_set_fw_dtim_tbtt()`.
  - Notifications: `iwl_mvm_rx_beacon_notif()`, missed-beacon handlers, stored-beacon RX reinjection, probe-response data update, channel-switch start/error handling.
- Configuration and behavior:
  - TSF sharing tries to co-locate AP/STA interfaces with compatible beacon intervals to reduce drift.
  - Context layout and flags depend on interface type, firmware capabilities (`NEW_BEACON_TEMPLATE`, CSA/TBTT offload, FILS support, short beacon notif, TWT/11ax), and module params (`disable_11ax`, `disable_11be`).
  - Beacon template ABI is versioned: old v6, CSA-aware v7, newer v9 with FILS/link-id/BTWT offsets.
- Dependencies: tight integration with mac80211 VIF/BSS/link state, firmware MAC/link/beacon command structs, internal station helpers, channel-switch/time-event logic, debug trigger infrastructure, and rate tables from wiphy bands.
- Integration role: this is the main translator between mac80211 virtual interface semantics and firmware MAC-context/beacon programming. It also handles FW-originated MAC events that feed back into mac80211 connection loss, beacon loss, CSA completion, and stored-beacon RX paths.
- Risks:
  - The file mixes old single-link and newer link-aware logic; assumptions like “link ID == MAC ID” appear in notification handling and could become brittle if that invariant changes.
  - Resource assignment failures (`no free ID`, `no free TSF`) are hard failures during interface bring-up.
  - Beacon parsing (`TIM`, CSA/ECSA/TWT IE offsets) assumes well-formed templates; malformed templates degrade features rather than necessarily failing early.
  - Notification parsing is version-sensitive and concurrency-sensitive, using RCU plus mutex assumptions.
- Study notes: read in layers:
  1. `iwl_mvm_mac_ctxt_init()` for ID/TSF policy.
  2. `iwl_mvm_mac_ctx_send()` and per-type builders for upload semantics.
  3. Beacon template senders for transmit-side firmware programming.
  4. RX notification handlers for runtime MAC event feedback.
