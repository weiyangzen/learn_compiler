# Research: sources/bpf-next/net/rxrpc/output.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/output.c`
- Purpose: central transmit path. It provides transport dispatch (`do_udp_sendmsg()`), ACK allocation/fill/send, DATA/jumbo packet preparation, ABORT/reject/keepalive sends, and RESPONSE transmission. Important stateful helpers include `rxrpc_tx_backoff()`, `rxrpc_set_keepalive()`, `rxrpc_begin_rtt_probe()`, `rxrpc_prepare_data_packet()`, and `rxrpc_send_data_packet()`.
- Integration/risk/study: tightly coupled to call/peer congestion, RTT, PMTU, and timer state; it uses shared per-local scratch buffers (`local->kvec`, `local->bvec`, `tx_alloc`). Study the ACK reason/request-ACK heuristics, PMTU probe padding with `ZERO_PAGE(0)`, and `-EMSGSIZE` handling carefully, because send-side failures directly mutate peer PMTU and call completion behavior.
