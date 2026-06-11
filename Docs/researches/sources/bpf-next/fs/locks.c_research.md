# Research: sources/bpf-next/fs/locks.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/locks.c`
- Purpose: core VFS locking subsystem for BSD flock, POSIX record locks, OFD locks, and leases. This is the substrate that lockd plugs into through `lock_manager_operations`.
- Important symbols/config: lock context allocation is via `locks_get_lock_context()`; public primitives include `vfs_lock_file()`, `vfs_test_lock()`, `vfs_cancel_lock()`, `locks_delete_block()`, `locks_remove_posix()`, `locks_remove_file()`, and lease helpers such as `vfs_setlease()` / `__break_lease()`. Global state includes per-CPU `file_lock_list`, `blocked_hash` for deadlock detection, and slab caches for contexts/locks/leases.
- Dependencies/integration: lockd relies on deferred-lock support here: `FILE_LOCK_DEFERRED`, `lm_notify`, `lm_grant`, `lm_get_owner`, `lm_put_owner`, and `locks_delete_block()` are the key interfaces used by `svclock.c`. Tracepoints are emitted via `trace/events/filelock.h`, and `/proc/locks` walks the global structures under `CONFIG_PROC_FS`.
- Risks: concurrency is intricate. POSIX lock insertion, blocker trees, and deadlock detection require consistent use of `flc_lock`, `blocked_lock_lock`, and `file_rwsem`; lock managers must obey the async `->lock()` contract precisely. Lease breaking mixes signals, callbacks, and wait queues, so incorrect `lm_*` implementations can wedge callers.
- Study notes: for lockd work, focus on `__locks_insert_block`, `__locks_delete_block`, `locks_wake_up_blocks`, `posix_lock_inode`, and the `vfs_lock_file()` contract comment. Those explain how remote lock managers are expected to integrate with the VFS.
