# Research: sources/bpf-next/fs/btrfs/props.c

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/props.c`
- Purpose: inode property subsystem built on Btrfs xattrs under `XATTR_BTRFS_PREFIX`. It validates, stores, loads, applies, and inherits supported properties.
- Important symbols: `struct prop_handler` defines the property plugin contract (`validate`, `apply`, `extract`, `ignore`, `inheritable`); `prop_handlers_ht` is a hash table keyed by `btrfs_name_hash`; main entry points are `btrfs_validate_prop()`, `btrfs_set_prop()`, `btrfs_load_inode_props()`, `btrfs_inode_inherit_props()`, and `btrfs_props_init()`.
- Supported property in visible code: only `"btrfs.compression"` via `prop_compression_*`. Validation accepts normal compression names plus `"no"`/`"none"`; apply toggles inode flags and may set filesystem incompat bits for `COMPRESS_LZO`/`COMPRESS_ZSTD`; ignore suppresses useless xattrs on non-file/non-directory inodes.
- Dependencies/config: uses xattr helpers (`btrfs_setxattr`), directory-item iteration over `BTRFS_XATTR_ITEM_KEY`, inode/runtime flag handling, metadata reservation helpers (`btrfs_block_rsv_add/release`), compression helpers, and root/path traversal.
- Integration role: bridges persistent xattr storage and in-memory inode state. `iterate_object_props()` scans xattr items in the fs tree, filters by prefix and hashed handlers, then invokes a callback to apply values. Inheritance copies extractable parent properties into new child inodes.
- Risks: `btrfs_set_prop()` performs xattr write before `apply()`, then rolls back on apply failure; rollback failure is ignored. The inheritance path assumes current callers reserve one metadata item and notes this will need revision if more inheritable properties are added. Hash lookup narrows candidates but exact name matching is still required.
- Study notes: the handler abstraction is narrow but extensible; adding a new property means extending `prop_handlers[]`, implementing storage/application semantics, and revisiting reservation assumptions.
