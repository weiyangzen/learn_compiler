# Research: sources/bpf-next/net/can/j1939/socket.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/socket.c`
- Purpose: user-facing J1939 socket implementation (`CAN_J1939`) covering bind/connect, send/recv, per-socket filtering, errqueue notifications, and per-socket transport-session queuing.
- Important symbols: `j1939_sk_recv_match_one()` applies bind/connect/filter logic; `j1939_sk_alloc_skb()` builds outgoing payload skbs plus `j1939_sk_buff_cb`; `j1939_sk_send_loop()` segments large writes into TP-sized chunks and queues/activates `j1939_session`s; `j1939_sk_errqueue()` emits timestamping/abort metadata.
- Bind/connect model: `j1939_sk_bind()` attaches the socket to a CAN ifindex via `j1939_netdev_start()`, registers local NAME/SA usage, and inserts the socket into `priv->j1939_socks`. `j1939_sk_connect()` sets destination NAME/DA/PGN and requires prior bind. `j1939_sk_release()` waits for pending skbs or aborts active sessions.
- Receive path: `j1939_sk_recv()` clones matching skbs to all subscribed sockets except the origin. Matching combines socket state, broadcast permission, source/destination NAME/SA logic, PGN filter, and optional `SO_J1939_FILTER` entries.
- Socket options: supports `SO_J1939_FILTER`, `SO_J1939_PROMISC`, `SO_J1939_ERRQUEUE`, and `SO_J1939_SEND_PRIO`. Errqueue support integrates with timestamping flags and carries protocol-specific stats via netlink attributes in `opt_stats`.
- Concurrency/lifetime: separate locks guard socket list membership, filter arrays, and per-socket session queue. `j1939_sk_sock_destruct()` is RCU-deferred and performs the final `j1939_priv_put()` to avoid racing RX callbacks that still dereference `priv`.
- Risks/study notes: teardown on device unregister is complex (`j1939_sk_netdev_event_unregister()` rescans and forcibly unbinds sockets). The session queue ordering/activation logic is important for transport correctness and backpressure; it depends on balanced `j1939_sock_pending_add/del()` and session refs.
