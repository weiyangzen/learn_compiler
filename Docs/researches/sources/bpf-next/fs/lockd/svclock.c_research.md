# Research: sources/bpf-next/fs/lockd/svclock.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svclock.c`
- Purpose: server-side blocked-lock state machine. It tracks pending NLM locks, integrates VFS deferred locking callbacks, retries timed work, sends GRANTED callbacks, and manages lockowner objects shared with VFS.
- Important symbols/config: global blocked queue is `nlm_blocked` protected by `nlm_blocked_lock`; `struct nlm_block` lifetime is kref-based via `nlmsvc_release_block()`. Core APIs are `nlmsvc_lock()`, `nlmsvc_testlock()`, `nlmsvc_unlock()`, `nlmsvc_cancel_blocked()`, `nlmsvc_retry_blocked()`, and `nlmsvc_grant_reply()`. `nlmsvc_lock_operations` exposes `lm_notify`, `lm_grant`, and owner ref hooks to `fs/locks.c`.
- Dependencies/integration: depends on VFS file locking (`vfs_lock_file`, `vfs_test_lock`, `vfs_cancel_lock`, `locks_delete_block`), lockd RPC helpers (`nlm_alloc_call`, `nlm_async_call`), and file/host management from sibling lockd files. The retry timer in `svc.c` wakes lockd so `nlmsvc_retry_blocked()` can process this list.
- Risks: comments explicitly acknowledge weak synchronization around the global blocked list; RPC callbacks can requeue blocks while others traverse them. `nlmsvc_grant_release()` notes a known rule violation because release may grab a mutex from RPC callback context. Cookie matching drives `GRANTED_RES` correlation, so uniqueness and lifetime matter.
- Study notes: `nlmsvc_lock()` has three important modes: immediate grant, async/deferred local filesystem handling, and protocol-level “blocked” tracking for lockd callbacks. `nlmsvc_find_lockowner()` plus `nlmsvc_locks_init_private()` explain how remote `svid`/host pairs become VFS lock owners.
