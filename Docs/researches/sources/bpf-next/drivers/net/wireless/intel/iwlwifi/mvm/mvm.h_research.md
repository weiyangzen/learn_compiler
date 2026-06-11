# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mvm.h

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mvm.h`

Purpose: central private header for the `iwlmvm` opmode. It defines the driver’s core state (`struct iwl_mvm`), per-interface/per-link/per-queue/per-BA-session data structures, capability helpers, constants, status bits, and the cross-file function surface for nearly every MVM subsystem.

Important symbols/configuration:
- `struct iwl_mvm` is the main integration object: transport/fw pointers, mac80211 `hw`, mutex/work items, scan state, NVM, queue state, thermal/PTP/MEI/FTM/RFI/quota/power state, BAID map, PHY contexts, vif maps, and debugfs blobs.
- `struct iwl_mvm_vif` and `struct iwl_mvm_vif_link_info` model per-VIF and per-link state, including AP STA IDs, PHY context assignment, per-link QoS params, low-latency flags, CSA/session protection, WoWLAN rekey/IPv6 offload state, beacon filtering, and debugfs overrides.
- Queue/reorder path types are explicit: `struct iwl_mvm_txq`, `struct iwl_mvm_dqa_txq_info`, `struct iwl_mvm_reorder_buffer`, `struct iwl_mvm_baid_data`.
- Capability/version helpers gate behavior off firmware TLVs or command versions, e.g. `iwl_mvm_has_new_rx_api()`, `iwl_mvm_has_mld_api()`, `iwl_mvm_has_rlc_offload()`, `iwl_mvm_is_lar_supported()`, `iwl_mvm_has_quota_low_latency()`.
- Status and policy enums are pervasive: scan status/type, SMPS request sources, low-latency causes, TDLS channel-switch state, queue status, thermal/power modes.
- `DEFINE_GUARD(mvm, ...)` establishes RAII-style mutex locking for code using `guard(mvm)(mvm)`.

Dependencies:
- Heavy coupling to Linux wireless/mac80211/cfg80211 types, kernel infra (`work_struct`, timers, RCU, debugfs, thermal, PTP), and many iwlwifi internal headers (`fw-api.h`, `fw/runtime.h`, `iwl-trans.h`, `sta.h`, `iwl-nvm-*`, `mei/iwl-mei.h`).
- ABI/version logic depends on firmware command IDs, notification versions, and TLV capability flags.

Integration role:
- This header is the contract tying together `ops.c`, `nvm.c`, `power.c`, `phy-ctxt.c`, `quota.c`, `ptp.c`, `offloading.c`, `rfi.c`, and many other MVM files.
- Most subsystem entry points are declared here: RX handlers, MAC/PHY programming, scan/quota/power/NVM/PTP/RFI/FTM/TDLS/MEI helpers, and mac80211 callbacks.

Risks:
- Concurrency is central and subtle: some fields require `mvm->mutex`, some require `time_event_lock`, some are RCU-protected, some require wiphy+mutex together.
- Many behaviors are firmware-version dependent; wrong version/capability checks can silently select incompatible command layouts.
- `struct iwl_mvm` is very large and cross-cutting, so lifecycle/reset bugs can easily leak across subsystems.

Study notes:
- Read this header as a subsystem map first: `iwl_mvm`, `iwl_mvm_vif`, `iwl_mvm_vif_link_info`, queue/BAID structs, then the inline capability helpers.
- Pay attention to comments documenting lock rules and semantic fields like `fw_link_id`, `low_latency`, `phy_ctxt`, `scan_status`, and `status` bits.
