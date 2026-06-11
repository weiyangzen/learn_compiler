# Research: sources/bpf-next/fs/ext4/xattr.h

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/ext4/xattr.h`
- Purpose: ext4 xattr on-disk ABI/header definitions plus helper macros and public prototypes used by the ext4 xattr subsystem.
- Important symbols: `struct ext4_xattr_header`, `ext4_xattr_ibody_header`, `ext4_xattr_entry`; name-index constants such as `EXT4_XATTR_INDEX_USER`, `..._SECURITY`, `..._HURD`; size/layout macros `EXT4_XATTR_LEN`, `EXT4_XATTR_NEXT`, `EXT4_XATTR_SIZE`, `IHDR`, `IFIRST`, `BFIRST`.
- Configuration hooks: `CONFIG_EXT4_FS_SECURITY` gates `ext4_init_security()`, `CONFIG_LOCKDEP` gates `ext4_xattr_inode_set_class()`. `EXT4_INODE_HAS_XATTR_SPACE()` encodes whether inline xattrs can exist in the inode.
- Integration role: exposes the lock helpers `ext4_write_lock_xattr()` / `...unlock...`, public APIs like `ext4_xattr_get/set`, deletion helpers, cache lifecycle, and inode-space expansion used by the rest of ext4.
- Risks: macros perform raw pointer arithmetic over packed on-disk data; callers must validate bounds before use. `EXT4_XATTR_SIZE_MAX` is intentionally larger than current UAPI max for corruption checking, so “allowed for consistency checks” and “user-settable” are not the same concept.
- Study notes: read this header alongside `xattr.c`; the meaning of `e_value_offs`, `e_value_inum`, and `e_hash` is central to understanding inline, block-backed, and EA-inode-backed values.
