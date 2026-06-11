# Research: sources/bpf-next/fs/hfsplus/extents.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/extents.c`
- Purpose: HFS+ extent-tree logic, block mapping, file growth, truncate, and fork freeing.
- Important symbols: `hfsplus_ext_cmp_key()` and `hfsplus_ext_build_key()` define extent-record ordering; cached overflow state is managed by `__hfsplus_ext_write_extent()`, `__hfsplus_ext_read_extent()`, and `__hfsplus_ext_cache_extent()`; `hfsplus_get_block()`, `hfsplus_file_extend()`, `hfsplus_file_truncate()`, and `hfsplus_free_fork()` are the main allocation/data-path routines.
- Dependencies/integration: uses the allocation bitmap in `bitmap.c`, B-tree search/mutation, inode-local extent cache state under `extents_lock`, and HFS+ dirty-flag conventions for metadata files and regular inodes.
- Risks/study notes: HFS+ extends the classic design to 8 extents per record and 32-bit block counts, but still uses a write-behind cached overflow record whose dirty state can be triggered even on reads. Truncate paths temporarily drop the tree lock around bitmap freeing, so lock ordering and revalidation are important when studying concurrency.
