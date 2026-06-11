# Research: sources/bpf-next/fs/utimes.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/utimes.c`
Purpose: VFS helper and syscall layer for updating file timestamps (`atime`/`mtime`/`ctime`) through `utimensat`, compatibility syscalls, and fd/path-based entrypoints.

- Important symbols: `vfs_utimes()` performs the actual attribute update; `do_utimes()` dispatches between fd and path forms; `SYSCALL_DEFINE4(utimensat)` is the modern syscall; legacy/compat wrappers include `futimesat`, `utimes`, `utime`, `utime32`, and `utimensat_time32`.
- Configuration and ABI: supports `AT_SYMLINK_NOFOLLOW` and `AT_EMPTY_PATH` on path-based calls; `__ARCH_WANT_SYS_UTIME` and `CONFIG_COMPAT_32BIT_TIME` select old ABI shims. `UTIME_NOW` and `UTIME_OMIT` are validated centrally via `nsec_valid()`.
- Dependencies: VFS pathname lookup (`filename_lookup()`), mount write accounting (`mnt_want_write()`), inode delegation break handling (`notify_change()`, `break_deleg_wait()`), user-copy helpers for several time layouts.
- Integration role: canonicalizes user ABI variants into `timespec64[2]` and a single `vfs_utimes()` path, minimizing duplication while preserving legacy semantics.
- Risks: subtle permission and semantics differences depend on `notify_change()`/`setattr_prepare()` behavior outside this file; old timeval-based paths must reject truncated invalid microseconds before conversion; callers must note the special early return when both timestamps are `UTIME_OMIT`.
- Study notes: compare `utimensat` with the older syscalls to understand how Linux preserved ABI while converging internally on `timespec64`.
