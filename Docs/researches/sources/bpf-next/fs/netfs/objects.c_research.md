# Research: sources/bpf-next/fs/netfs/objects.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/objects.c`
Purpose: allocation, initialization, destruction, and refcount tracing for netfs I/O requests and subrequests. Important symbols: `netfs_alloc_request()`, `netfs_put_request()`, `netfs_put_failed_request()`, `netfs_alloc_subrequest()`, `netfs_put_subrequest()`, `netfs_clear_subrequests()`, and async cleanup via `cleanup_work` plus RCU. Dependencies/integration: uses module-global mempools/slabs unless filesystem-specific pools are supplied, registers requests in procfs, and calls filesystem hooks `init_request/free_request/free_subrequest`. Risks: lifetime is multi-layered (refcount, workqueue cleanup, RCU, subrequest backrefs, direct-bv unpinning), so request teardown order is important.
