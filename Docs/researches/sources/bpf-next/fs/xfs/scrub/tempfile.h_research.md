# Research: sources/bpf-next/fs/xfs/scrub/tempfile.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/tempfile.h`
- Purpose: exported API and config stubs for tempfile-based repair helpers.
- Important symbols: declarations for create/release, metadir adjustment, temp inode locking, prealloc/copyin/set-isize/roll, local copyout, and `xrep_is_tempfile`.
- Dependencies: real APIs exist only under `CONFIG_XFS_ONLINE_REPAIR`; otherwise a very small stub surface is provided.
- Integration role: keeps repair callers decoupled from the implementation details in `tempfile.c`.
- Risks: the non-repair stub set is intentionally incomplete, so only code already guarded by repair config should call most helpers.
- Study notes: the only explicit non-repair behavioral stub here is `xrep_tempfile_iolock_both`, which degrades to locking just the scrub target.
