# Research: sources/bpf-next/fs/fuse/dev.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/dev.c`
- **Purpose:** Core `/dev/fuse` transport implementation: request allocation, queueing, read-side delivery to the daemon, write-side reply handling, notifications, aborts, polling, splice support, and connection lifecycle.
- **Important symbols:** Request lifecycle centers on `fuse_req`, `fuse_get_req`, `fuse_request_end`, `__fuse_simple_request`, and `fuse_simple_background`; queueing uses `fuse_iqueue` and per-device `fuse_pqueue`; `fuse_dev_do_read` sends requests/forgets/interrupts to userspace; `fuse_dev_do_write` consumes replies and notifications; `fuse_abort_conn` is the global teardown path; ioctl handlers provide clone, backing-file, and sync-init operations.
- **Dependencies/config:** Depends on many FUSE internals, tracepoints, splice/pipe APIs, mm/pagecache helpers, signal/waitqueue primitives, miscdevice registration, and optional io-uring helpers from `dev_uring.c`.
- **Integration role:** This is the central message bus between kernel VFS/FUSE logic and userspace daemons. Most other FUSE files eventually route requests or notifications through here.
- **Risks:** Heavy concurrency and state-flag coupling (`FR_*` bits) make correctness subtle. Abort behavior spans multiple queues and lock domains. Reply matching relies on `unique` IDs and hashed processing queues.
- **Study notes:** Start with the request lifecycle: allocation -> queue -> `/dev/fuse` read -> userspace -> `/dev/fuse` write -> completion. Then study special cases: interrupts, forget batching, notifications, background throttling, abort.
