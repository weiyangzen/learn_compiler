# Research: sources/bpf-next/include/net/9p/transport.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/9p/transport.h`
- Purpose: plugin interface for 9P transports such as fd/tcp/rdma.
- Important symbols: port/depth defaults, `struct p9_trans_module`, transport registry helpers (`v9fs_register_trans`, `v9fs_get_trans_by_name`, etc.), and `MODULE_ALIAS_9P`.
- Integration role: allows the generic 9P client to remain transport-agnostic while transport modules provide create/close/request/cancel/zero-copy/show-options callbacks and advertise capabilities like `supports_vmalloc`.
- Risks: semantics vary by transport, especially `pooled_rbuffers` and `zc_request`; client code must respect those capability bits rather than assuming full flexibility.
- Study notes: the transport API is intentionally small. Most client/transport coupling happens through request lifecycle and negotiated message-size constraints.
