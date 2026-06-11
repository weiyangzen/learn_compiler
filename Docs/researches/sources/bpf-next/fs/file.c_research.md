# Research: sources/bpf-next/fs/file.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/file.c`
- Purpose: owns per-process file descriptor table lifecycle, allocation, duplication, close-range operations, and safe lookup/reference acquisition for `struct file *`.
- Important symbols: `alloc_fd()`, `expand_files()/expand_fdtable()`, `dup_fd()`, `fd_install()`, `file_close_fd_locked()`, `close_range`, `__fget_files_rcu()`, `fdget()/fdget_pos()`, `replace_fd()`, `receive_fd()`, `ksys_dup3()`. Refcount slowpath is `__file_ref_put()`.
- Dependencies/integration: relies on `files_struct`/`fdtable` bitmaps, RCU publication, `file_ref_*`, RLIMIT_NOFILE, `security_file_receive()`, `filp_close()`, and task file-table sharing semantics.
- Risks: heavy concurrency surface around resize vs install, close vs lookup, and dup-to-uninitialized-slot races; code explicitly returns `-EBUSY` for the “allocated but not yet installed” dup2/dup3 race instead of overwriting a reserved slot.
- Study notes: two-level bitmap (`open_fds` plus `full_fds_bits`) is the core scalability trick; `__fget_light()` avoids ref bumps when `files->count == 1`, while RCU-safe lookup paths defensively handle `SLAB_TYPESAFE_BY_RCU` reuse.
