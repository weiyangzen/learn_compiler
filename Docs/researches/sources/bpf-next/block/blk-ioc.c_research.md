# Research: sources/bpf-next/block/blk-ioc.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-ioc.c`
- Purpose: manages task `io_context` objects and, when enabled, per-queue/per-context `io_cq` associations for I/O schedulers.
- Important symbols/config: cache `iocontext_cachep`, ref/lifetime helpers (`put_io_context()`, `exit_io_context()`), task priority API `set_task_ioprio()`, fork inheritance `__copy_io()`, and under `CONFIG_BLK_ICQ` the icq lookup/create/destroy paths (`ioc_lookup_icq()`, `ioc_find_get_icq()`, `ioc_clear_queue()`).
- Dependencies: task locking, creds/security hook `security_task_setioprio()`, scheduler elevator hooks (`init_icq`, `exit_icq`), radix tree + RCU for fast lookup, queue lock ordering.
- Integration role: provides per-task I/O priority state and optional scheduler-private per-task/per-queue context objects used in I/O issue paths.
- Risks: icq teardown is concurrency-heavy and uses async work to avoid lock inversion with `queue_lock`; hint pointer and radix tree are RCU-protected, so lifetime assumptions are subtle.
- Study notes: separate the always-present `io_context` lifecycle from the optional `io_cq` attachment layer. The latter exists only for schedulers that need per-task queue state.
