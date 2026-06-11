# Research: sources/bpf-next/fs/afs/flock.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/flock.c`
- **Purpose:** Implements AFS-backed POSIX/BSD file locking, including client-side wait queues and periodic server lock extension.
- **Key symbols:** `afs_lock()`, `afs_flock()`, `afs_do_setlk()`, `afs_do_getlk()`, `afs_lock_work()`, `afs_next_locker()`, vnode `lock_state`, and `afs_lock_manager`.
- **Dependencies/integration:** Uses vnode status/permissions validation, RPC lock operations from `fsclient.c`, and per-vnode lists of pending/granted locks. VFS `file_lock` objects are mirrored into AFS-private queues through `afs_fl_copy_lock()` / `afs_fl_release_private()`.
- **Risks/study notes:** The state machine is subtle: local VFS lock granting is layered on top of a single server lock, so shared locks can bypass queue order and starve peers. Signal interruption, callback-based retry, and deferred unlock workqueue behavior are all correctness-sensitive.
