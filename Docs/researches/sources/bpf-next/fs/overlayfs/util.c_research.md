# Research: sources/bpf-next/fs/overlayfs/util.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/util.c`
Purpose: shared overlayfs utilities for write accounting, path selection, dentry/inode flag handling, xattrs, metacopy/redirect/verity helpers, copy-up synchronization, index cleanup, and inode attribute copying.

- Important symbols:
  - Write/freeze helpers: `ovl_get_write_access()`, `ovl_want_write()`, `ovl_start_write()`, `ovl_drop_write()`.
  - Export/xino helpers: `ovl_can_decode_fh()`, `ovl_indexdir()`, `ovl_index_all()`, `ovl_verify_lower()`.
  - Stack helpers: `ovl_stack_alloc/cpy/put/free()`, `ovl_alloc_entry()`, `ovl_free_entry()`.
  - Path/dentry helpers: `ovl_path_type()`, `ovl_path_upper/lower/lowerdata/real/realdata()`, `ovl_dentry_upper/lower/lowerdata/real()`, `ovl_dentry_set_lowerdata()`.
  - Flag/state helpers: `ovl_set_upperdata()`, `ovl_has_upperdata()`, `ovl_dentry_set_opaque()`, `ovl_layer_set_xwhiteouts()`, `ovl_dentry_set_upper_alias()`.
  - Copy-up coordination: `ovl_already_copied_up()`, `ovl_copy_up_start()`, `ovl_copy_up_end()`.
  - Xattr/metadata helpers: `ovl_init_uuid_xattr()`, `ovl_get_dir_xattr_val()`, `ovl_xattr_table`, `ovl_check_setxattr()`, `ovl_set_impure()`, `ovl_check_protattr()`, `ovl_set_protattr()`.
  - Index/nlink helpers: `ovl_need_index()`, `ovl_nlink_start()`, `ovl_nlink_end()`, internal `ovl_cleanup_index()`.
  - Metacopy/redirect/verity helpers: `ovl_check_metacopy_xattr()`, `ovl_set_metacopy_xattr()`, `ovl_is_metacopy_dentry()`, `ovl_get_redirect_xattr()`, `ovl_validate_verity()`, `ovl_get_verity_digest()`.
  - `ovl_copyattr()` copies visible inode attributes from real upper/lower with idmap translation.
- Dependencies:
  - Bridges many callers in `namei.c`, `readdir.c`, `super.c`, xattr/copy-up code, and export paths.
  - Uses fs-verity, exportfs, xattrs, VFS permission/open paths, and mount idmaps.
- Integration role:
  - This is the subsystem utility layer. It codifies common semantics so lookup, readdir, copy-up, and mount code share the same interpretation of path type, upperdata, xattrs, and indexing.
- Risks:
  - Several helpers rely on memory barriers for lockless visibility (`ovl_dentry_set_lowerdata()`, `ovl_set_upperdata()`, `ovl_inode_update()`).
  - `ovl_get_redirect_xattr()` validates strict redirect formats; malformed xattrs become operational failures.
  - Copy-up and persistent nlink/index cleanup are highly stateful and easy to get wrong under races.
  - `ovl_copyattr()` directly mirrors real inode metadata, so callers must ensure correct realpath selection.
- Study notes:
  - This file explains many implicit invariants used elsewhere.
  - The `ovl_xattr_table` is the definitive mapping from logical overlay xattrs to trusted/user namespaces.
  - Understanding `ovl_path_type()` makes the rest of the subsystem much easier.
