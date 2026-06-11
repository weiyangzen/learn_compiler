# Research: sources/bpf-next/fs/ext2/xattr.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/xattr.c`
- Purpose and integration: full ext2 extended attribute implementation, including on-disk block parsing, get/list/set/delete flows, block sharing by content hash, superblock feature enabling, and mbcache-backed deduplication.
- Important symbols/config: `ext2_xattr_get()`, `ext2_xattr_list()`, `ext2_xattr_set()`, `ext2_xattr_delete_inode()`, `ext2_xattr_set2()`, and cache helpers (`ext2_xattr_cache_insert/find`, `ext2_xattr_rehash`) are the main flow. `ext2_xattr_handler_map` and `ext2_xattr_handlers[]` connect namespace handlers. Locking centers on `EXT2_I(inode)->xattr_sem` plus buffer-head locks.
- Risks and study notes: this file manipulates packed on-disk layouts directly, so offset validation and refcount handling are the main correctness boundaries. Shared-EA block cloning/reuse is subtle: in-place updates happen only for exclusive blocks, otherwise blocks are cloned or deduplicated. Also note quota/block accounting and sync behavior during xattr updates.
