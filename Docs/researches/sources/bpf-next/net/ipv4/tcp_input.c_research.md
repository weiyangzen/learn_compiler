# Research: sources/bpf-next/net/ipv4/tcp_input.c

Source group: `group-004072-435b0a78c673`
Grouped report: `Docs/researches/groups/group-004072-435b0a78c673_research.md`

## `sources/bpf-next/net/ipv4/tcp_input.c`

This file is the core IPv4 TCP receive/ACK engine for established sockets, handshake transitions, loss recovery, SACK/DSACK/RACK handling, delayed ACK policy, receive-buffer autotuning, and listener-side SYN processing. The visible code covers both the fast path (`tcp_rcv_established`) and the slow/stateful path (`tcp_rcv_state_process`), plus the machinery that turns incoming ACKs and data into congestion-control signals, retransmission decisions, socket state transitions, and receive-queue updates.

Important symbols and configuration:
- ACK/result flags (`FLAG_*`) are the internal event vocabulary passed through `tcp_ack()`, `tcp_clean_rtx_queue()`, and `tcp_fastretrans_alert()`.
- Feature gates: `CONFIG_TLS_DEVICE` (`clean_acked_data_*`), `CONFIG_CGROUP_BPF` (`bpf_skops_*`), `CONFIG_IPV6`, `CONFIG_SMC`, `CONFIG_TCP_AO`, `CONFIG_SYN_COOKIES`.
- Heavy sysctl usage shapes behavior at runtime: delayed ACK, ECN/AccECN, reordering thresholds, pacing ratios, receive/send buffer limits, syncookies, challenge-ACK rate limits, compressed SACK ACK timers, MTU probing, F-RTO, invalid ACK ratelimiting.
- Key entry points: `tcp_rcv_established()`, `tcp_ack()`, `tcp_data_queue()`, `tcp_validate_incoming()`, `tcp_conn_request()`, `tcp_rcv_synsent_state_process()`, `tcp_enter_loss()/tcp_enter_recovery()/tcp_enter_cwr()`.

Dependencies and integration role:
- Depends on `net/tcp.h` data structures (`tcp_sock`, `inet_connection_sock`, `tcp_skb_cb`) and many helpers from the broader TCP stack: retransmit queue walking, congestion-control callbacks, ECN helpers, timer helpers, request-socket logic, MPTCP hooks, BPF sockops hooks, and tracepoints.
- Integrates directly with congestion-control modules via `icsk_ca_ops` (`ssthresh`, `cong_avoid`, `cong_control`, `pkts_acked`, `in_ack_event`, `undo_cwnd`), so this file is where ACK/data processing is translated into generic CC events.
- Owns receive-side queue management for in-order and out-of-order data, including coalescing/collapse/pruning under memory pressure, and listener-side SYN request creation including Fast Open and syncookie paths.

Behavioral structure worth studying:
- `tcp_ack()` is the central ACK pipeline: validates old/future ACKs, updates `snd_una`/window, tags SACK state, cleans retransmit queue, updates RTT/min RTT/RTO, generates delivery-rate samples, invokes fast-retransmit/loss logic, then runs congestion control and recovery retransmission.
- Loss recovery is layered: Reno fallback, SACK scoreboard maintenance, RACK-based loss marking, DSACK-based undo, PRR-based cwnd reduction, TLP processing, F-RTO handling, and timeout-driven loss entry.
- Data receive path splits into in-order (`tcp_queue_rcv`) and out-of-order (`tcp_data_queue_ofo`) handling, with SACK bookkeeping (`tcp_sack_new_ofo_skb`, `tcp_sack_remove`) and aggressive memory-management fallbacks (`tcp_prune_queue`, `tcp_prune_ofo_queue`, `tcp_collapse_*`).
- Handshake processing is still routed through this file: SYN-SENT processing, passive-open request creation, ECN/AccECN negotiation, Fast Open SYN-ACK handling, and promotion to `TCP_ESTABLISHED`.

Risks and sharp edges:
- The file is state-dense and counter-dense: `packets_out`, `sacked_out`, `lost_out`, `retrans_out`, `delivered`, `undo_*`, `high_seq`, `tlp_high_seq`, `reordering`, `rcv_nxt`, `snd_una`, and SACK caches must stay mutually consistent.
- Many branches depend on subtle sequencing/timestamp wraparound rules (`before()/after()`, PAWS, replay-window logic, SNE updates for TCP-AO); regressions here can cause spurious resets, ACK storms, or stalled recovery.
- Memory-pressure paths are intentionally destructive: OFO pruning, queue collapse, and window clamping trade throughput/performance for survivability.
- Fast path correctness depends on exact header prediction invariants (`pred_flags`, aligned timestamp parsing, zero-window/ofo/urgent-data exclusion); small changes can silently disable the fast path or mis-handle packets.
- AccECN logic is particularly nuanced: byte-counter inference, ambiguous option deltas, interaction with delayed ACK heuristics, and fallback/fail modes.

Study notes:
- Read in this order: `tcp_rcv_established()` -> `tcp_validate_incoming()` -> `tcp_ack()` -> `tcp_clean_rtx_queue()` -> `tcp_fastretrans_alert()` -> `tcp_data_queue()`.
- Track the major queues separately: retransmit RB-tree, receive queue, out-of-order RB-tree, and request-socket queue.
- The visible file is effectively the receive-side control plane for Linux TCP: packet validation, ACK interpretation, delivery accounting, loss inference, and state-machine transitions all converge here.
