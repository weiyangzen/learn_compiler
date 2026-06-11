# Research: sources/bpf-next/fs/cramfs/inode.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/cramfs/inode.c`
Purpose: main CramFS VFS implementation: mount/read-super, inode creation, directory traversal, page-cache reads, optional direct-MTD mmap, and teardown. Important symbols: `struct cramfs_sb_info`, `cramfs_read_super()`, `get_cramfs_inode()`, block readers (`cramfs_read`, `cramfs_blkdev_read`, `cramfs_direct_read`), `cramfs_read_folio()`, directory ops, and transport-specific fill-super paths for blockdev/MTD. Dependencies are the on-disk `cramfs_super`/`cramfs_inode` layout, MTD/blockdev helpers, the decompressor in `uncompress.c`, and a global `read_mutex` guarding shared read/decompress state. Integration role: end-to-end read-only filesystem implementation; risks/study notes include a small global two-buffer block cache, special handling for “direct pointer” extended block pointers, direct mmap only when linear physical memory is available and layout permits it, and many format sanity checks in `cramfs_read_super()`.
