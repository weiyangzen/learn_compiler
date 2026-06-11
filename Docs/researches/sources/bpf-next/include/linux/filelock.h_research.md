# Research: sources/bpf-next/include/linux/filelock.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/filelock.h`
- Purpose: central kernel file locking / lease / delegation API and data structures.
- Important symbols: lock type flags `FL_*`, `struct file_lock_core`, `struct file_lock`, `struct file_lease`, manager callback tables, VFS entry points (`vfs_lock_file`, `posix_lock_file`, `break_lease`, `break_deleg`, etc.), and extensive no-op fallbacks under `!CONFIG_FILE_LOCKING`.
- Dependencies/integration: tightly coupled to VFS `struct file/inode`, NFS lock state (`<linux/nfs_fs_i.h>`), wait queues, list management, and fcntl lease/delegation paths.
- Risks/study notes: this interface is concurrency-heavy and configuration-heavy. Memory-order comments around `locks_inode_context()`/lease breaking matter. The split between `file_lock_core` and `file_lock` is important for list/blocker infrastructure. When `CONFIG_FILE_LOCKING` is off, semantics degrade to stubs that often return `-ENOLCK` or `-EINVAL`.
