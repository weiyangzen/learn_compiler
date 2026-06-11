# Research: sources/bpf-next/include/net/inet_connection_sock.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_connection_sock.h`
- Purpose: main infrastructure for connection-oriented INET sockets, especially TCP-like protocols.
- Important symbols: `struct inet_connection_sock_af_ops`, `struct inet_connection_sock`, timer constants/state, accept-queue helpers, timer manipulation helpers, PMTU and ping-pong ACK helpers.
- Dependencies/integration: extends `inet_sock`; embeds request-sock queues, retrans/delack/keepalive timers, congestion-control/ULP hooks, and AF-specific callbacks.
- Risks/study notes: several timer fields are manipulated locklessly with acquire/release semantics; the large `icsk_ca_priv` fixed buffer is effectively an in-struct plugin ABI for congestion control.
