# Research: sources/bpf-next/fs/lockd/svcshare.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svcshare.c`
- Purpose: DOS-style share reservation tracking for lockd. It is separate from POSIX byte-range locks and maintains a per-file linked list of `struct nlm_share`.
- Important symbols/config: `nlmsvc_share_file()` inserts or updates a share after conflict checks on `(requested access & existing mode)` and `(requested mode & existing access)`; `nlmsvc_unshare_file()` removes the matching host/owner entry; `nlmsvc_traverse_shares()` bulk-cleans shares for matching hosts.
- Dependencies/integration: operates on `struct nlm_file` from `svcsubs.c` and is invoked from `svcproc.c` and `svc4proc.c` for `SHARE`/`UNSHARE` procedures. Uses `nlmsvc_file_cannot_lock()` from lockd core and raw `kmalloc` storage with owner bytes packed after the struct.
- Risks: no explicit locking is visible here around `file->f_shares`, so callers must ensure appropriate serialization; owner comparison is bytewise and assumes stable owner-handle contents; unshare returns success even when absent by spec, which can mask state drift.
- Study notes: this is not VFS `file_lock` based. It is a lightweight lockd-only reservation layer used for DOS share semantics, so it is worth studying separately from `svclock.c`.
