# Research: sources/bpf-next/net/sched/act_skbedit.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_skbedit.c`
- Purpose: metadata-only skb editor for priority, queue mapping, mark, packet type, and “inherit DS field into priority”.
- Important symbols/deps: `tcf_skbedit_init()` parses independent attrs plus `TCA_SKBEDIT_FLAGS`, validates pkt type and queue-mapping range hashing (`SKBEDIT_F_TXQ_SKBHASH`), rejects RX-side software queue-mapping unless `skip_sw`, and stores settings in `tcf_skbedit_params`. `tcf_skbedit_act()` applies edits in sequence, using `ipv4_get_dsfield()` / `ipv6_get_dsfield()` and `skb_set_queue_mapping()`.
- Risks/study notes: software supports combining several flags, but offload setup is effectively one-mode-at-a-time and rejects TX queue mapping / inherit-dsfield. Mark editing defaults to mask `0xffffffff` unless a mask attr is supplied. Study the distinction between `is_tcf_skbedit_tx_queue_mapping()` and `is_tcf_skbedit_rx_queue_mapping()` in offload behavior.
