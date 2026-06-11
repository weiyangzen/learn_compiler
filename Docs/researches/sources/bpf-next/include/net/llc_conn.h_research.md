# Research: sources/bpf-next/include/net/llc_conn.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_conn.h`
- Purpose: internal LLC connection/socket header defining per-socket state, timers, sequencing fields, retransmit queues, and connection-processing APIs.
- Important symbols: `struct llc_timer`; `struct llc_sock` with embedded `struct sock` first; helpers `llc_sk()`, `llc_set_backlog_type()`, `llc_backlog_type()`; connection APIs like `llc_conn_state_process`, `llc_conn_send_pdu`, `llc_lookup_established`.
- Dependencies: timers, `net/llc_if.h`, `net/sock.h`, Linux LLC userspace ABI types, device tracking, skb queues.
- Integration role: `llc_sock` is the concrete transport state carrying SAP linkage, local/remote LLC addresses, retry/timer state, sliding-window variables (`vS`, `vR`, `k`, `rw`), and unacked-PDU queueing for the LLC type 2 engine.
- Risks: many protocol flags are packed as single bytes with implicit semantics (`p_flag`, `f_flag`, `s_flag`, `data_flag`, `cause_flag`); `skb->cb` last-byte backlog tagging is fragile; timer and device lifetime handling are subtle because the struct holds both `net_device *` and `netdevice_tracker`.
- Study notes: this is the main “connection object” definition. Cross-reference fields against action/event names to reconstruct the protocol state machine.
