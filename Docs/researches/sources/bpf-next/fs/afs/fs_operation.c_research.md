# Research: sources/bpf-next/fs/afs/fs_operation.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/fs_operation.c`
- **Purpose:** Shared execution framework for fileserver-directed operations, covering allocation, vnode I/O serialization, RPC issue/wait, callback/error handling, and cleanup.
- **Key symbols:** `afs_alloc_operation()`, `afs_begin_vnode_operation()`, `afs_wait_for_operation()`, `afs_put_operation()`, `afs_do_sync_operation()`, plus the custom vnode I/O lock helpers.
- **Dependencies/integration:** Every higher-level path in `dir.c`, `file.c`, `inode.c`, `flock.c`, and `dir_silly.c` routes through this object. It also feeds server selection/probe state and invokes per-op hooks like `success`, `aborted`, `failed`, `edit_dir`, and `put`.
- **Risks/study notes:** This file is where local serialization and remote retry semantics meet. The ad hoc I/O lock is intentionally not a mutex because unlock may happen on a different thread. Study `dv_before`, `cb_break_before`, and `modification` setup here before reading status-commit logic in `inode.c`.
