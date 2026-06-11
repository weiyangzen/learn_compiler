# Research: sources/bpf-next/fs/fs_struct.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fs_struct.c`
- **Purpose:** Implements task `fs_struct` manipulation: root/pwd replacement, cloning, unsharing, and teardown.
- **Important symbols:** `set_fs_root` and `set_fs_pwd` swap paths under `fs->seq`; `chroot_fs_refs` rewrites matching root/pwd references across all tasks; `copy_fs_struct` clones the structure with path refs; `exit_fs` and `free_fs_struct` handle refcounted destruction; `unshare_fs_struct` installs a private copy for the current task.
- **Dependencies/config:** Uses tasklist traversal, `task_lock`, seqlocks, path reference helpers, and slab cache `fs_cachep`.
- **Integration role:** Core process-filesystem-state management used by chroot/unshare/exit paths and by any code that changes cwd/root.
- **Risks:** Global task scan in `chroot_fs_refs` is expensive and locking-sensitive; comments indicate intentional lock elision in `copy_fs_struct`, so correctness depends on broader `fs_struct` semantics.
- **Study notes:** Distinguish path refcounting from `fs_struct->users` refcounting. The seqlock protects path pair consistency, not lifetime by itself.
