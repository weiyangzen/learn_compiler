# Research: sources/bpf-next/fs/d_path.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/d_path.c`
- Purpose: constructs pathname strings from dentries/mounts for kernel and syscall consumers, with lockless/RCU-friendly retry behavior under rename/mount races.
- Important symbols: `struct prepend_buffer`, `prepend_*` helpers, `prepend_path()`, `__d_path()`, `d_absolute_path()`, `d_path()`, `dynamic_dname()`, `dentry_path_raw()`, `SYSCALL_DEFINE2(getcwd, ...)`.
- Core algorithm: walks parent dentries backwards into a caller buffer using prepend semantics. Uses `rename_lock` and `mount_lock` sequence counters with retry, and `copy_from_kernel_nofault()` to survive transient mismatches between dentry name pointer and length during concurrent rename.
- Dependencies: dentry/path/mount internals, RCU, seqcount APIs, pathname root from `current->fs`, VFS custom `d_dname` operations.
- Integration role: shared path-rendering utility for procfs/debugging/syscalls and any kernel code that must format a stable textual path without globally blocking rename activity.
- Risks/study notes: output pointers can start mid-buffer; callers must use the returned pointer, not the original buffer base. Fault-tolerant copies may transiently fill `'x'` garbage until seqretry discards it. Return codes from `prepend_path()` distinguish absolute-root, detached mount, and “escaped” cases.
