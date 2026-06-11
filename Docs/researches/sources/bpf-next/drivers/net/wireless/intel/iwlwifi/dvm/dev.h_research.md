# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/dev.h

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/dev.h`

Purpose: central DVM private header for runtime driver state, per-context/per-station data, calibration data, and device-family config hooks. It is the state contract shared across the DVM implementation; `commands.h` is explicitly reserved for firmware API structs.

Important symbols/configuration:
- Core thresholds/constants: CT-kill temperatures, RTS/MPDU sizing, default beacon/retry limits, noise placeholder `IWL_NOISE_MEAS_NOT_AVAILABLE`, continuous trace period, BT coupling threshold, reload timing limits.
- Aggregation state machine: `enum iwl_agg_state`, `struct iwl_ht_agg`, `struct iwl_tid_data`.
- Per-mac80211 private storage: `struct iwl_station_priv`, `struct iwl_vif_priv`.
- RXON/context model: `enum iwl_rxon_context_id`, `struct iwl_rxon_context`; tracks active/staging RXON images, QoS, WEP keys, HT state, queue/fifo mappings.
- Device/family config indirection: `struct iwl_hw_params`, `struct iwl_dvm_bt_params`, `struct iwl_dvm_cfg` with hooks like `set_hw_params`, `set_channel_switch`, `nic_config`, `temperature`.
- Main driver object: `struct iwl_priv` contains transport/fw pointers, queues, handlers, scan state, calibration/thermal/BT/WoWLAN state, work items, timers, statistics, NVM data, and firmware event pointers.

Dependencies:
- Linux core/mac80211 types plus many local Intel headers: transport (`iwl-trans.h`), NVM/debug/hardware defs, fw image/notification wait, power/LED/rate-scaling/thermal-throttle modules.
- Inline helpers depend on `struct ieee80211_vif`, RXON flag definitions, and bitmaps.

Integration role:
- Defines the ABI between most DVM `.c` files. `iwl_priv` and `iwl_rxon_context` are the backbone for mac80211 ops, scan/power/BT/thermal handling, firmware command submission, and restart flows.
- Mac80211 private area sizing in `mac80211.c` must match `struct iwl_station_priv` / `struct iwl_vif_priv`.

Risks:
- Extremely stateful; many fields have locking assumptions (`sta_lock`, `mutex`, RCU, atomics) that are only partially documented here.
- `const struct iwl_rxon_cmd active` is intentionally mutated via cast elsewhere; that pattern is fragile.
- Large shared struct raises restart/resume consistency risk if a field is missed during teardown/reinit.

Study notes:
- Read this first when tracing any DVM path; nearly every module mutates `iwl_priv`.
- Follow `contexts[]`, `stations[]`, `tid_data[][]`, work structs, and status bits to understand lifetime and concurrency.
