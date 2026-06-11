# Research: sources/bpf-next/net/rxrpc/local_object.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/local_object.c`
- Purpose: owns local endpoint lifecycle, socket creation, lookup, reference management, and teardown. Key pieces are `rxrpc_local_cmp_key()` for address identity, `rxrpc_open_socket()` for UDP tunnel setup plus I/O thread start, and `rxrpc_lookup_local()` for lookup-or-create under `rxnet->local_mutex`.
- Integration/risk/study: depends on UDP tunnel hooks (`setup_udp_tunnel_sock`, `rxrpc_encap_rcv`, `rxrpc_encap_err_rcv`), namespace state, RCU, refcounts, and an `active_users` counter distinct from object refs. Service IDs intentionally do not participate in the lookup key, so conflicting service binds return `-EADDRINUSE`; shutdown is split across `rxrpc_unuse_local()`, `rxrpc_destroy_local()`, and RCU free, which makes lifetime auditing important.
