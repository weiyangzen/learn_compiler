# Research: sources/bpf-next/net/rxrpc/net_ns.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/net_ns.c`
- Purpose: per-network-namespace bring-up/teardown. `rxrpc_init_net()` seeds `rxnet->epoch`, initializes call/connection/local/peer containers, timers, work items, and `/proc/net/rxrpc/*` entries; `rxrpc_exit_net()` stops timers/work and destroys calls, connections, peers, and locals.
- Integration/risk/study: `rxrpc_service_conn_reap_timeout()` and `rxrpc_peer_keepalive_timeout()` only queue work while `rxnet->live` is true. The exit path deletes the peer-keepalive timer twice because the worker may rearm it, so timer/work ordering is deliberate and worth preserving.
