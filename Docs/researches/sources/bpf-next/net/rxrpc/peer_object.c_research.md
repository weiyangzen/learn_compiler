# Research: sources/bpf-next/net/rxrpc/peer_object.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/peer_object.c`
- Purpose: manages remote peer records. `rxrpc_peer_hash_key()`/`rxrpc_peer_cmp_key()` define identity, `rxrpc_lookup_peer()` does RCU lookup with lock-protected candidate insertion, `rxrpc_assess_MTU_size()` probes route MTU/header overhead, and the file also exports app-facing helpers for peer lookup, RTT, addresses, and app data.
- Integration/risk/study: peer identity includes the owning `local` pointer, so the same transport address on different locals becomes distinct peers. Route lookup failures leave conservative defaults; peer destruction is refcount+RCU based and `rxrpc_destroy_all_peers()` only reports leaks, which makes leak traces meaningful.
