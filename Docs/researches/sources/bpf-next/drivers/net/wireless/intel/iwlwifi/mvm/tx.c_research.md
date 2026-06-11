# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tx.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tx.c`

- Purpose: main MVM transmit datapath. It turns `sk_buff` frames into firmware TX commands, selects queues/rates/crypto/offload settings, handles TSO/A-MSDU splitting, and translates firmware TX/BA completions back into mac80211 status and reclaim operations.
- Important symbols: `iwl_mvm_tx_csum()` builds checksum/padding/A-MSDU offload bits; `iwl_mvm_set_tx_cmd*()` fills legacy TX command fields; `iwl_mvm_set_tx_params()` is the main old-vs-new TX API split; `iwl_mvm_tx_skb_non_sta()` and `iwl_mvm_tx_skb_sta()` are the public enqueue paths; `iwl_mvm_tx_mpdu()` owns per-TID sequencing/queue selection; `iwl_mvm_rx_tx_cmd*()` and `iwl_mvm_rx_ba_notif()` reclaim buffers and report status.
- Configuration and dependencies: heavily keyed off firmware/device capability checks such as `iwl_mvm_has_new_tx_api()`, `IWL_DEVICE_FAMILY_AX210/BZ`, `HAS_RATE_CONTROL`, checksum/GSO support, and firmware capabilities like TX power insertion. It depends on mac80211 frame parsing, IP/TCP/IPv6 helpers, transport TX/reclaim APIs, MEI/CSME copy hooks, and firmware debug trigger infrastructure.
- Integration role: this file is the boundary between mac80211’s abstract TX model and the transport/firmware queue model. It also feeds traffic accounting (`iwl_mvm_tx_airtime()`, `iwl_mvm_tx_pkt_queued()`), BA/session state, and low-level queue reconfiguration for shared queues.
- Risks: the code has many old/new firmware API bifurcations, so behavior depends strongly on device family and command version. Crypto handling has an explicit TODO about PTK rekey races for CCMP/GCMP table-based keys. Sequence control is patched only in the legacy command path after header copy. The new-API BA reclaim path updates `mvmsta->tid_data[i].lq_color` using loop index `i` rather than decoded `tid`, which is worth verifying.
- Study notes: follow the control flow `tx_skb_sta/non_sta -> set_tx_params -> iwl_trans_tx -> rx_tx_cmd/rx_ba_notif -> tx_reclaim`. For A-MSDU/TSO, the key policy is in `iwl_mvm_tx_tso()` and `iwl_mvm_max_amsdu_size()`. For failure analysis, `iwl_mvm_get_tx_fail_reason()` and debug-trigger calls show which statuses are surfaced.
