# Research: sources/bpf-next/fs/jfs/jfs_dmap.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_dmap.c`
- Purpose: core JFS block allocation map implementation: mount/unmount/sync, allocate/free/reallocate, allocation-group policy, persistent-map updates, filesystem growth, and discard enumeration. Key structures are `dmap`, `dmapctl`, and `bmap`; key algorithms include `dbAlloc*`, `dbFree*`, `dbAdjCtl`, `dbSplit`, `dbJoin`, `dbFindLeaf`, and the mount-time integrity helper `check_dmapctl()`.
- Dependencies/integration/risk: tightly coupled to metapages, transaction logging, inode locks, superblock geometry, discard support, and the summary-tree/buddy encoding defined in `jfs_dmap.h`. This is high-risk code: it mixes on-disk metadata mutation, recursive tree maintenance, lock ordering (`IREAD/IWRITE_LOCK` then `BMAP_LOCK`), error rollback, and corruption detection; study it by following one path end-to-end (for example `dbAlloc()` -> `dbAllocAG/Any` -> `dbAllocCtl/Dmap` -> `dbAdjCtl`).
