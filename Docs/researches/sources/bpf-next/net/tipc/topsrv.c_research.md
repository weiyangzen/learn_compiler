# Research: sources/bpf-next/net/tipc/topsrv.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/topsrv.c`
Implements the in-kernel TIPC topology server: listener creation, accept loop, per-connection object management, subscription receive/send workqueues, kernel-originated subscriptions, and event fanout back to sockets or looped-back kernel ports. Main data structures are `struct tipc_topsrv`, `struct tipc_conn`, and queued `outqueue_entry`, with ID allocation via `idr` and work serialization via ordered workqueues.

It depends on the subscription layer, TIPC sockets, address/message helpers, and socket callback hooks (`sk_user_data`, `sk_data_ready`, `sk_write_space`). Risks/study areas are lifetime and refcount handling under concurrent close/send/receive, manual module refcount adjustments around the listener socket, and the split between user-socket delivery and kernel loopback delivery in `tipc_topsrv_kern_evt()`.
