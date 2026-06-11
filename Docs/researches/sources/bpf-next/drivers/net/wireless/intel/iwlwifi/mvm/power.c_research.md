# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/power.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/power.c`

Purpose: manages device/MAC power-save configuration, U-APSD policy, beacon filtering / beacon abort configuration, WoWLAN power settings, and per-interface PM eligibility.

Important symbols/configuration:
- `iwl_mvm_power_build_cmd()` assembles `iwl_mac_power_cmd`: keep-alive, PS enable bits, SMPS enable, skip-DTIM policy, RX/TX timeout selection, LPRX, and U-APSD/snooze settings.
- `iwl_mvm_power_configure_uapsd()` computes AC flags, QNDP TID, snooze thresholds/windows, and different timeout profiles for D3 vs normal runtime.
- `iwl_mvm_power_allow_uapsd()` rejects U-APSD for misbehaving APs, some P2P/oppps cases, unsupported SCM U-APSD, or incompatible concurrent interface topologies.
- Beacon filter helpers: `iwl_mvm_enable_beacon_filter()`, `iwl_mvm_disable_beacon_filter()`, `_iwl_mvm_enable_beacon_filter()`, `iwl_mvm_power_set_ba()`.
- PM topology logic is in `iwl_mvm_power_set_pm()`: it inspects active BSS/P2P/AP/monitor interfaces and allows PM only in specific single-channel / multi-channel combinations.
- Device-level power state is updated by `iwl_mvm_power_update_device()`, while MAC-level state is pushed by `iwl_mvm_power_update_mac()` and `iwl_mvm_power_update_ps()`.

Dependencies:
- Consumes mac80211 vif/bss/QoS state, `iwlmvm_mod_params.power_scheme`, firmware capability/version checks, and per-vif debugfs overrides.
- Uses beacon filter command ABI and status bit `IWL_MVM_STATUS_IN_D3`.

Integration role:
- Connects runtime interface topology and policy knobs to firmware power commands.
- Also tracks and reacts to firmware U-APSD misbehaving-AP notifications by pinning AP addresses in `uapsd_misbehaving_ap_addr`.

Risks:
- PM/U-APSD enablement depends on many interacting conditions; regressions here can cause missed wakeups, poor latency, or excess power use.
- `iwl_mvm_power_set_pm()` is topology-heavy and assumes only certain interface multiplicities; behavior with newer MLO patterns should be checked carefully.
- Debugfs overrides can bypass normal invariants.

Study notes:
- Separate three layers when reading: device-wide PS (`POWER_TABLE_CMD`), per-MAC power command (`MAC_PM_POWER_TABLE`), and beacon filter/abort state.
- The active-interface iterators are key to understanding policy decisions.
