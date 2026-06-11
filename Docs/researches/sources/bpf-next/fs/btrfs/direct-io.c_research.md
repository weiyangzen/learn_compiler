# Research: sources/bpf-next/fs/btrfs/direct-io.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/direct-io.c`
- Purpose: implements Btrfs direct I/O read/write on top of iomap, including extent locking, pre-write reservation, NOCOW/COW selection, ordered extent management, bio submission, and fallback to buffered IO.
- Important symbols: lock/setup path `lock_extent_direct()`, mapping callbacks `btrfs_dio_iomap_begin()` / `btrfs_dio_iomap_end()`, write allocation helpers `btrfs_get_blocks_direct_write()`, `btrfs_new_extent_direct()`, `btrfs_create_dio_extent()`, bio completion `btrfs_dio_end_io()`, submission `btrfs_dio_submit_io()`, and user-visible entry points `btrfs_direct_write()` / `btrfs_direct_read()`.
- Dependencies/integration/risks: tightly integrated with `delalloc-space` reservations, ordered extents, extent maps, NOCOW checks, iomap DIO, and pagecache invalidation/writeback. Visible policy restrictions are important: direct write falls back for checksummed inodes, non-RAID0/non-SINGLE data profiles, compression/inline extents, and several NOWAIT/mmap alias cases. Main risks are deadlock avoidance around page faults/ordered extents, partial DIO handling with ordered extent splitting, and correctness of reserve/release on mixed NOCOW/COW paths.
