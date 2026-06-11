# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/utils.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/utils.c`

- Purpose: shared MVM utility layer for firmware command sending, rate-index conversion, antenna helpers, SMPS policy updates, statistics requests, low-latency/quota control, TCM traffic accounting, and a few connection/time helpers.
- Important symbols: `iwl_mvm_send_cmd*()` wrap transport commands and define the driver’s RFKILL/error semantics; `iwl_mvm_legacy_*rate*()` and `iwl_mvm_v3_rate_{from,to}_fw()` convert rate encodings across firmware generations; `iwl_mvm_update_smps*()` merges multiple SMPS requests; `iwl_mvm_request_statistics()` handles legacy vs system-statistics command versions; `iwl_mvm_update_low_latency()` and the `iwl_mvm_tcm_*()` family implement traffic classification and policy reactions.
- Configuration and dependencies: depends on firmware command/notification versioning, transport send/wait APIs, mac80211 interface iteration, firmware capabilities such as dynamic quota and UMAC scan, and power/quota/BT-coex helpers from elsewhere in MVM.
- Integration role: this is glue code used by many higher-level MVM paths. It normalizes firmware ABI differences, centralizes policy decisions such as low-latency and SMPS, and maintains cumulative radio/traffic measurements that feed power and coexistence behavior.
- Risks: `iwl_mvm_send_cmd()` deliberately hides `-ERFKILL` and `-EHOSTDOWN` unless `CMD_WANT_SKB` is set, so callers must know whether failures are being suppressed. `iwl_mvm_v3_rate_to_fw()` only generates legacy/HT/VHT and warns on HE, which matters if newer callers assume full-rate-format symmetry. TCM/low-latency code mixes atomic iteration, delayed work, mutex-guarded firmware updates, and statistics polling, so race analysis matters.
- Study notes: use this file to understand “policy” rather than queue mechanics. The rate conversion helpers are the link between TX completion data and mac80211-visible rates. The TCM path is the main place where airtime/packet counters become quota, scan, or disconnect decisions.
