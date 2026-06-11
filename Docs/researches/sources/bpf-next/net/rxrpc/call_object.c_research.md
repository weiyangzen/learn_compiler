# Research: sources/bpf-next/net/rxrpc/call_object.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/call_object.c`
Owns call lifecycle, refcounting, publication on sockets/namespaces, and deferred destruction. Core symbols are the public state/completion string tables, allocators (`rxrpc_alloc_call()`, `rxrpc_new_client_call()`), wakeup helper `rxrpc_poke_call()`, socket detach/release paths, and destroy/cleanup logic that tears down tx/rx buffers and drops bundle/peer/local/key references in process context. Integration is intentionally staged: a client call is published before connection setup finishes so other paths can observe it; study risks include the semaphore-based call limiters and the visible timeout assignment bug in `rxrpc_alloc_client_call()` where `umin(p->timeouts.normal, 1)` / `umin(p->timeouts.idle, 1)` cap configured values to `1` rather than enforcing a minimum.
