# Research: sources/bpf-next/fs/xfs/xfs_file.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_file.c`
- This is the main XFS file-operations implementation: read/write iterators, fsync, mmap fault paths, direct I/O, DAX, fallocate, reflink remap, open/release, and directory readdir/open/fsync wiring.
- Important branches are buffered vs DIO vs DAX writes, zoned-device special handling, atomic-write support, EOF zeroing, and fallocate modes (`PUNCH_HOLE`, `ZERO_RANGE`, `INSERT_RANGE`, `COLLAPSE_RANGE`, `UNSHARE_RANGE`, `ALLOCATE_RANGE`). Dependencies are extensive: iomap, dax, reflink, zone allocation, inode/layout locks, writeback, log forcing, and VFS notifications/sync helpers.
- Risks are mostly in lock-mode transitions and end-io size updates: shared-to-exclusive IOLOCK upgrades, `inode_dio_wait` placement, unaligned DIO retry logic, COW/unwritten conversion completion, and zoned space reservation accounting. Study note: read `xfs_file_write_checks` and the DIO helpers first; they explain most write-path invariants.
