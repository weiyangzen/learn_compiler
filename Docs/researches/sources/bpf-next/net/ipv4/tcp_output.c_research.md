# Research: sources/bpf-next/net/ipv4/tcp_output.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_output.c`
Purpose: core IPv4 TCP transmit-side engine. It builds SYN/SYNACK/data/ACK/RST/FIN packets, computes option layouts, manages write/retransmit queues, does MSS/MTU logic, pacing/TSQ scheduling, retransmission helpers, and active open setup.

Important symbols/configuration:
- Packet timestamping and sequencing: `tcp_mstamp_refresh()`, `tcp_event_new_data_sent()`, `tcp_rate_skb_sent()`, `tcp_update_skb_after_send()`.
- Option planning/writing: `struct tcp_out_options`, `tcp_syn_options()`, `tcp_synack_options()`, `tcp_established_options()`, `tcp_options_write()`.
- Fast paths and queueing: `__tcp_transmit_skb()`, `tcp_write_xmit()`, `tcp_queue_skb()`, `tcp_fragment()`, `tso_fragment()`, `tcp_trim_head()`.
- Flow control / cwnd / nagle / TSO sizing: `tcp_select_window()`, `__tcp_select_window()`, `tcp_cwnd_validate()`, `tcp_nagle_test()`, `tcp_tso_segs()`, `tcp_tso_should_defer()`.
- PMTU and probing: `tcp_sync_mss()`, `tcp_current_mss()`, `tcp_mtup_init()`, `tcp_mtu_probe()`.
- Connection setup/control packets: `tcp_connect_init()`, `tcp_connect()`, `tcp_make_synack()`, `tcp_send_synack()`, `tcp_send_fin()`, `tcp_send_active_reset()`, `__tcp_send_ack()`.

Dependencies and integration role:
- Heavy dependency on `net/tcp.h` internals and per-socket state (`tcp_sock`, `inet_connection_sock`, skb control block).
- Optional integrations are compile/runtime gated: MPTCP, SMC, TCP AO, TCP MD5, cgroup BPF header-option callbacks, IPv6 checksuming, ECN/AccECN.
- Hands packets to AF-specific transmit via `icsk_af_ops->queue_xmit` (`ip_queue_xmit` / `inet6_csk_xmit`).
- Works closely with timer/recovery paths: loss probes, retransmit queues, TSQ deferral, pacing timer, window probes.

Risks:
- Very stateful accounting: `packets_out`, `retrans_out`, `lost_out`, `sk_wmem_alloc`, `snd_nxt/write_seq`; fragmentation/collapse bugs can silently corrupt recovery behavior.
- TCP option packing is space-constrained and order-sensitive; interactions among SACK, TS, AccECN, MPTCP, AO/MD5, Fast Open, and BPF options are easy regression points.
- Concurrency is subtle around deferred work (`TSQ`, timers, BH context) and cloned/skb ownership transitions.
- MTU probing and queue coalescing mutate queued skb structure aggressively; mistakes affect correctness and wire format.

Study notes:
- Read around `__tcp_transmit_skb()` first; it is the main transmit assembly path.
- Then trace `tcp_write_xmit()` for send policy and `__tcp_retransmit_skb()` / `tcp_xmit_retransmit_queue()` for loss recovery output behavior.
- Cross-reference with `tcp_timer.c` and `tcp_recovery.c` for how timers and RACK drive these helpers.
