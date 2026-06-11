# Research: sources/bpf-next/fs/overlayfs/super.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/super.c`
Purpose: overlayfs superblock construction/destruction, layer/work/index setup, overlap checks, root inode creation, and filesystem registration.

- Important symbols/configuration:
  - Dentry ops: `ovl_d_real()` resolves metadata/data real dentries, including lazy lowerdata lookup for metacopy; `ovl_dentry_revalidate*()` propagates revalidation to real upper/lower dentries.
  - Inode lifecycle: `ovl_alloc_inode()`, `ovl_free_inode()`, `ovl_destroy_inode()`.
  - Workdir/index setup:
    - `ovl_workdir_create()`, `ovl_make_workdir()`, `ovl_get_workdir()`
    - `ovl_get_indexdir()` verifies/stores root origin/upper file handles and cleans index contents.
  - Layer setup:
    - `ovl_get_upper()`, `ovl_get_layers()`, `ovl_get_lowerstack()`, `ovl_get_fsid()`, `ovl_get_data_fsid()`.
  - Safety/policy helpers:
    - `ovl_lower_dir()` gates features on file-handle support.
    - `ovl_check_overlapping_layers()` and trap setup prevent recursive/overlapping layer usage.
    - `ovl_init_uuid_xattr()` is invoked for persistent overlay fsid/uuid when applicable.
  - `ovl_fill_super_creds()` is the main mount constructor; `ovl_fill_super()` wraps it under creator creds.
- Dependencies:
  - Consumes `params.h` parsing state and almost all overlay helpers from `overlayfs.h`.
  - Uses VFS mount cloning, anon bdev allocation, export ops, xattr support checks, and fs_context APIs.
- Integration role:
  - Central mount-time orchestrator. It converts validated mount parameters into cloned layer mounts, feature flags, work/index dirs, the root overlay inode, and registered superblock ops.
- Risks:
  - Feature fallback is extensive; mount outcomes depend on underlying fs capabilities (xattrs, file handles, tmpfile, rename whiteout, d_type, UUID uniqueness).
  - Overlap/in-use detection is subtle and critical to prevent recursive corruption.
  - Volatile mount behavior depends on error-sequence sampling and persistent dirty markers.
- Study notes:
  - Follow `ovl_fill_super_creds()` top to bottom for mount flow.
  - Distinguish `workbasedir` from `workdir`; `indexdir` can replace `workdir`.
  - `ovl_get_root()` shows how root merge semantics and flags differ from ordinary lookup-created dentries.
