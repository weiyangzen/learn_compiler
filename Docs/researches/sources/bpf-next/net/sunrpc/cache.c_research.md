# Research: sources/bpf-next/net/sunrpc/cache.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/cache.c`
- Purpose: generic SUNRPC cache framework used by auth-related caches and userspace upcall channels.
- Important symbols: `sunrpc_cache_lookup_rcu`, `sunrpc_cache_update`, `cache_check[_rcu]`, deferred-request machinery, `/proc` and pipefs channel plumbing, text helpers `qword_add`, `qword_addhex`, `qword_get`.
- Dependencies: procfs, rpc_pipe_fs, workqueues, RCU, tracing, and per-cache callbacks supplied through `struct cache_detail`.
- Integration role: provides hash-table cache storage, validity/expiry tracking, request deferral, userspace upcall/downcall transport, seqfile exposure, and periodic cleaning. Files like `svcauth_gss.c` plug custom cache types into this layer.
- Risks: subtle synchronization between validity bits, expiry, deferred waiters, and queue readers; upcall payloads are capped to one page; request deferral is globally capped and may randomly discard old/new deferrals under pressure.
- Study notes: mentally split it into four subsystems: cache entry lifecycle, deferred request wakeup, userspace channel I/O, and procfs/pipefs registration.
