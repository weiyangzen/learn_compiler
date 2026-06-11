# Research: sources/bpf-next/fs/smb/server/connection.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/connection.c`
- Purpose: lifecycle, registry, I/O loop, transport plumbing, procfs reporting, and teardown logic for live ksmbd connections.
- Important symbols: global `conn_list` and `conn_list_lock`; `ksmbd_conn_wq` deferred release queue; ref helpers `ksmbd_conn_get/put`; allocator/free path; request enqueue/dequeue; `ksmbd_conn_handler_loop()`; transport init/destroy; `stop_sessions()`.
- Dependencies: transport backends (`transport_tcp`, `transport_rdma`), misc/server helpers, hash table and waitqueue primitives, procfs if enabled.
- Integration role: the per-connection execution backbone. It owns request receive, status transitions, connection-global request accounting, and safe deferred destruction of transports/sockets.
- Risks: teardown is concurrency-heavy. The comments show a deliberate design to avoid freeing transports from RCU softirq or non-sleeping contexts. `stop_sessions()` still contains an inline last-ref free path separate from the workqueue release model, so this is a sensitive area for lifecycle changes.
- Study notes: `ksmbd_conn_handler_loop()` enforces RFC1002 framing, PDU size caps, dialect-dependent max message size, and inflight request limits before dispatching. `ksmbd_conn_free()` only frees thread-owned buffers immediately; full object release is refcounted and deferred.
