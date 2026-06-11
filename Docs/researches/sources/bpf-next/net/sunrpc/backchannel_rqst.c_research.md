# Research: sources/bpf-next/net/sunrpc/backchannel_rqst.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/backchannel_rqst.c`
- Purpose: backchannel request preallocation, lookup, reuse, and teardown for RPC callback handling.
- Important symbols/config: `BC_MAX_SLOTS`, `xprt_setup_bc`, `xprt_destroy_bc`, `xprt_lookup_bc_request`, `xprt_complete_bc_request`, `xprt_free_bc_rqst`.
- Dependencies: `rpc_xprt`, `rpc_rqst`, XDR buffer helpers, service wakeup helpers, and transport-specific backchannel ops.
- Integration role: manages a transport-local pool of page-backed `rpc_rqst` objects used for incoming callback requests, including dynamic top-up under demand and safe requeue/free on session changes.
- Risks: fixed PAGE_SIZE send/receive buffers constrain callback payload sizing; slot accounting (`bc_alloc_count`, `bc_alloc_max`, `bc_slot_count`) is concurrency-sensitive; freeing vs requeueing depends on session lifetime and `connect_cookie`.
- Study notes: the main split is “generic wrappers” (`xprt_setup_backchannel`, `xprt_destroy_backchannel`, `xprt_free_bc_request`) versus the default implementation (`xprt_setup_bc`, `xprt_destroy_bc`, `xprt_free_bc_rqst`).
