# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/tdls.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/tdls.c`
- Purpose: TDLS control plane and peer-state management, including frame construction/parsing, queued-packet hold/restore, auto-TDLS heuristics, and firmware TDLS config commands.
- Important symbols/configuration: `mwifiex_send_tdls_data_frame()` and `mwifiex_send_tdls_action_frame()` build encapsulated/public TDLS frames; `mwifiex_process_tdls_action_frame()` parses peer capabilities into `sta_ptr->tdls_cap`; `mwifiex_tdls_oper()` dispatches create/config/enable/disable link actions; auto-TDLS uses `auto_tdls_list`, `auto_tdls_timer`, RSSI thresholds, and `cfg80211_tdls_oper_request()`.
- Dependencies: pulls in WMM queues, 11n/11ac capability helpers, reorder cleanup, cfg80211 TDLS APIs, and station-list helpers from `util.c`.
- Integration role: TDLS sits across TX, RX, peer bookkeeping, and firmware config. RX path in `sta_rx.c` feeds TDLS action parsing; TX path marks TDLS packets.
- Risks: packet hold/restore mutates queues under spinlock and depends on skb data starting with peer MAC; list/queue interactions are subtle. Auto-TDLS RSSI formula uses `peer->rssi = nflr - snr`, so downstream code interprets “more negative is better” and logs `-rssi`; easy to misread. `mwifiex_disable_all_tdls_links()` iterates `sta_list` without an obvious list-safe variant while also causing state changes.
- Study notes: separate the two frame formats: encapsulated data-path TDLS frames vs public action frames. Peer capability caching in `sta_ptr->tdls_cap` is the key substrate for later enable/config logic.
