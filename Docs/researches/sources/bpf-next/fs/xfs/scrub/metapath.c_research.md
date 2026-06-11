# Research: sources/bpf-next/fs/xfs/scrub/metapath.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/metapath.c`
- Purpose: scrubs and optionally repairs metadata-directory-tree paths so that well-known metadata files are reachable at the expected metadir path and point to the expected inode.
- Important symbols/config: `struct xchk_metapath`, setup dispatch `xchk_setup_metapath` with `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA` specializations, validation path `xchk_metapath`, and repair helpers `xrep_metapath_try_link` / `_try_unlink` / `_link` / `_unlink` under `CONFIG_XFS_ONLINE_REPAIR`.
- Dependencies/integration: integrates metadir inode pointers from mount/quota/rtgroup state, directory lookup and child add/remove helpers, parent pointers when enabled, per-operation space reservations, inode locking, and transaction rolling.
- Risks/study notes: repair is deliberately last-stage because it needs to create directory structure, own transactions, and take ILOCKs freely. The unlink path must handle stale or bogus child inode numbers and optionally remove parent pointers in tandem.
