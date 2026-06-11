# Research: sources/bpf-next/fs/jfs/jfs_imap.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_imap.h`
- Purpose: defines the on-disk IAG/control-page layout and the in-core inode map structures/macros.
- Important symbols: `struct iag`, `struct iagctl[_disk]`, `struct dinomap_disk`, `struct inomap`; macros `INOTOIAG`, `IAGTOLBLK`, `INOPBLK`, plus sizing constants like `EXTSPERIAG`, `MAXIAGS`, `MAXAG`.
- Configuration semantics: `wmap` is working allocation state, `pmap` is persistent allocation state; `inosmap` marks extents with available backed inodes, `extsmap` marks free extents.
- Dependencies: includes `jfs_txnmgr.h`; uses `pxd_t`, `atomic_t`, and VFS `struct inode`.
- Integration role: consumed by `jfs_imap.c` and any code that needs to interpret inode allocation metadata or update persistent maps during commit.
- Risks: this is another layout-critical header; comments encode subtle bitmap semantics and list-head invariants that the allocator/free logic depends on.
- Study notes: the distinction between `wmap` and `pmap` is central to understanding JFS transaction semantics for inode allocation/free.
