# Research: sources/bpf-next/include/net/sock.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/sock.h`
Purpose: core networking socket contract for `struct sock`, `struct sock_common`, `struct proto`, per-socket locking, queueing, memory accounting, callbacks, timestamps, and routing/cache helpers. Important symbols: `socket_lock_t`, `sock_hold()/sock_put()`, `sk_add_backlog()`, `sock_set_flag()`, `sock_orphan()/sock_graft()`, `sk_dst_*`, `sk_stream_*`, `proto_register()`, and the many `sk_*` field aliases mapping `struct sock` onto `sock_common`. Dependencies/integration: sits under most of net core and transports, depends heavily on RCU, refcounting, sk_buff ownership, namespace/cgroup/memcg hooks, and per-protocol `struct proto` ops. Risks/study notes: layout is ABI-sensitive inside kernel (`sock_common` shared with timewait/request variants), many fields are conditionally compiled, and correctness depends on strict lock/RCU/refcount discipline; study this first when tracing socket lifetime, queue ownership, or per-protocol method dispatch.
