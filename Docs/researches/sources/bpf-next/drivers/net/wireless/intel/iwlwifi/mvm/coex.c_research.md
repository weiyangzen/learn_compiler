# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/coex.c

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/coex.c`
- Purpose: Bluetooth/Wi-Fi coexistence policy layer, including initial BT config, per-link SMPS/Tx-power reactions, channel inhibition masks, and TX priority decisions.
- Important symbols: `iwl_ci_mask` static CI tables; `iwl_mvm_send_bt_init_conf()` programs BT coexistence mode/modules; `iwl_mvm_bt_notif_per_link()` applies RSSI/SMPS/reduced-Tx-power policy; `iwl_mvm_bt_coex_notif_handle()` computes/sends `BT_COEX_CI`; helpers expose agg-time, MIMO, antenna, TPC, and TX-priority decisions.
- Dependencies: firmware notifications/commands from `fw/api/coex.h`, traffic load (`mvm->tcm`), vif/link state, and constants from `constants.h`.
- Integration role: consumes BT notifications and current interface/channel state to constrain rate control, antenna selection, TX power, and channel planning across the rest of MVM.
- Risks: many policy branches depend on firmware capability/schema version and device family; RCU/mutex comments explicitly note races in TX-path readers; “primary/secondary” CI selection mixes low-latency priority with load heuristics.
- Study notes: pair this with `constants.h` thresholds and places that call `iwl_mvm_bt_coex_*()` from rate control or TX code.
