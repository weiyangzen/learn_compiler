# Research: sources/bpf-next/fs/ext2/super.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/super.c`
- Purpose and integration: core ext2 superblock / mount lifecycle implementation. It owns fs_context parsing, `fill_super`, remount/reconfigure, freeze/unfreeze, sync, statfs, export/NFS hooks, inode cache setup, quota wiring, and module registration via `ext2_fs_type`.
- Important symbols/config: `ext2_error()` persists `EXT2_ERROR_FS` and enforces `errors=` policy; `ext2_param_spec[]` and `ext2_fs_context` define mount parsing; `ext2_fill_super()` validates on-disk geometry, feature bits, block size, inode size, group descriptors, DAX eligibility, counters, xattr cache, and root inode; `ext2_sops`, `ext2_export_ops`, and `ext2_context_ops` connect VFS operations. Behavior is heavily gated by `CONFIG_QUOTA`, `CONFIG_EXT2_FS_XATTR`, `CONFIG_EXT2_FS_POSIX_ACL`, and `CONFIG_FS_DAX`.
- Risks and study notes: lots of corruption handling and cleanup paths, so failure unwinding is important to trace. Mount defaults merge parsed options with on-disk defaults in `ext2_set_options()`, which matters for reproducing runtime behavior. `ext2_reconfigure()` explicitly refuses effective DAX toggling on remount and ext2 DAX is marked deprecated with a removal warning.
