# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/wmm.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/wmm.c`
- Purpose: mwifiex WMM TX-path core. It owns AC/TID priority mapping, per-destination/per-TID RA queues, packet enqueue/dequeue, firmware WMM-status parsing, and 11n BA/AMSDU trigger logic.
- Important symbols/config: global `tos_to_tid`, `tos_to_tid_inv`, `ac_to_tid`, `wmm_info_ie`, module param `disable_tx_amsdu`, and queue-selection helpers such as `mwifiex_wmm_setup_queue_priorities`, `mwifiex_wmm_downgrade_tid`, `mwifiex_wmm_add_buf_txqueue`, `mwifiex_dequeue_tx_packet`, `mwifiex_wmm_process_tx`.
- Dependencies/integration/risk/study: tightly coupled to `11n.h` aggregation helpers, TDLS state helpers, `if_ops` transport callbacks, skb queues, atomics, and spinlocks. The file is the scheduling bridge between mac80211-facing SKBs and firmware TX submission. Main risks are shared mutable global TID maps, pointer handoff across lock boundaries with later revalidation, and subtle accounting around `tx_pkts_queued` vs `pkts_paused`; study the BA setup threshold/randomization and the distinction between infra single-RA queues vs RA-based queuing.
