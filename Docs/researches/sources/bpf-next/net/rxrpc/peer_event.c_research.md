# Research: sources/bpf-next/net/rxrpc/peer_event.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/peer_event.c`
- Purpose: handles peer-directed asynchronous events: ICMP/errqueue processing, keepalive scheduling, and PMTU probing feedback. `rxrpc_input_error()` maps errqueue skbs to peers, `rxrpc_adjust_mtu()` shrinks peer MTU/data limits, `rxrpc_peer_keepalive_worker()` sends VERSION keepalives, and `rxrpc_input_probe_for_pmtud()` advances the PMTU search.
- Integration/risk/study: depends on peer hash lookup, call error-target lists, local-use refs, and the bucketed `peer_keepalive[]` scheduler in `struct rxrpc_net`. The address reconstruction in `rxrpc_lookup_peer_local_rcu()` is protocol-origin-sensitive, and PMTU state (`good/trial/bad/lost/pending`) is a compact state machine that will be easy to break with seemingly small changes.
