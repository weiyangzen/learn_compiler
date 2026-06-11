# Research: sources/bpf-next/fs/ext4/xattr.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/ext4/xattr.c`
- Purpose: core ext4 extended-attribute engine for get/list/set/delete, supporting three storage modes visible here: in-inode xattrs, shared external xattr blocks via `i_file_acl`, and large-value EA inodes.
- Important symbols: `check_xattrs()` and `ext4_xattr_check_block()` validate on-disk structures and checksums; `xattr_find_entry()` performs name lookup; `ext4_xattr_get()` / `ext4_listxattr()` are read-side entry points; `ext4_xattr_set_handle()` / `ext4_xattr_set()` implement transactional mutation; `ext4_expand_extra_isize_ea()` reflows inode xattrs when inode extra size grows.
- Large-value path: `ext4_xattr_inode_*` routines overload inode timestamps/version fields to store EA inode refcount/hash, read/write EA inode payloads, cache by content hash, and manage quota/refcount/orphan state. `ext4_xattr_inode_lookup_create()` deduplicates identical large values.
- Shared-block path: `ext4_xattr_block_cache_insert/find()` and `ext4_xattr_cmp()` enable block sharing by whole-block hash/content match; `ext4_xattr_release_block()` decrements or frees shared EA blocks; `ext4_xattr_rehash()` recomputes block hash after edits.
- Dependencies/integration: tightly coupled to ext4 journaling (`handle_t`, `ext4_journal_*`), inode/block allocation, quota, mbcache, metadata checksum support, fast-commit exclusion, inline-data handling, and xattr handlers declared in companion files.
- Risks: many corruption and race edges are handled manually here: offset arithmetic, refcount wraparound, replay across journal restarts, block-sharing races, quota rollback, and legacy Lustre/signed-hash compatibility. The code deliberately mutates in-memory entry fields during teardown to prevent duplicate decrements across transaction restarts.
- Study notes: follow the main write path in order `ext4_xattr_set_handle()` -> ibody/block lookup -> `ext4_xattr_ibody_set()` / `ext4_xattr_block_set()` -> `ext4_xattr_set_entry()`. For read path, compare `ext4_xattr_ibody_get()` versus `ext4_xattr_block_get()`. The comments at top describe the on-disk layout and locking model accurately.
