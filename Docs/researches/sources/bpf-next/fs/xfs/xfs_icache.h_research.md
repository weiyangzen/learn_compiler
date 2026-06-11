# Research: sources/bpf-next/fs/xfs/xfs_icache.h

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_icache.h`
- Purpose: public declarations for inode-cache lookup/reclaim/blockgc/inodegc APIs and the generic inode-cache walk filter structure.
- Important symbols/config: `struct xfs_icwalk` plus user-visible walk flags `XFS_ICWALK_FLAG_SYNC`, `UID`, `GID`, `PRID`, `MINFILESIZE`; `xfs_iget` flags `XFS_IGET_CREATE`, `UNTRUSTED`, `DONTCACHE`, `INCORE`, `NORETRY`; exported helpers for reclaim, blockgc, and inodegc workers.
- Dependencies/integration/risks: this is the primary control surface other XFS code uses to interact with cache lookup and background cleanup. Study note: the include guard is historically named `XFS_SYNC_H`, not an icache-specific name, which is easy to misread during navigation.
