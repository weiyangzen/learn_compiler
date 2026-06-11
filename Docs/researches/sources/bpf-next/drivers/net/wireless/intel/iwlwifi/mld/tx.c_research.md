# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.c

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.c`
- Purpose: main MLD TX datapath for iwlwifi, covering TXQ allocation/removal, command building, rate/antenna selection, MPDU/TSO send, and firmware TX completion/BA reclaim handling.
- Important symbols: `iwl_mld_allocate_txq()`/`iwl_mld_add_txq_list()` manage FW queues; `iwl_mld_fill_tx_cmd()` and `iwl_mld_get_offload_assist()` encode TX metadata/checksum offload; `iwl_mld_tx_mpdu()`/`iwl_mld_tx_tso()` are the send path; `iwl_mld_handle_tx_resp_notif()` and `iwl_mld_handle_compressed_ba_notif()` reclaim SKBs and report status.
- Dependencies: heavy use of mac80211 (`ieee80211_txq`, `tx_info`, link/vif state), transport ops (`iwl_trans_*`), firmware command IDs from `fw/api/*`, and local STA/VIF/link helpers from `sta.h`, `iface.h`, `hcmd.h`.
- Integration role: bridges mac80211 TX queues and skb metadata into Intel firmware TX commands, then converts firmware completion notifications back into mac80211 TX status and per-station accounting.
- Risks: concurrency is subtle (`add_txqs_lock`, `tx_request`, RCU arrays, BH disabling); queue-id selection has many vif-type branches and deliberate drops; checksum/TSO logic only supports specific IPv4/IPv6 cases; antenna toggling on failures affects retry behavior and depends on station auth state.
- Study notes: trace `iwl_mld_tx_skb()` end-to-end with `iwl_trans_tx()` and `iwl_trans_reclaim()`; pay attention to `fw_rates_ver_3` conversions and MLO link resolution via `IEEE80211_TX_CTRL_MLO_LINK`.
