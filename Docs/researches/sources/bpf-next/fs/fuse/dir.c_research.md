# Research: sources/bpf-next/fs/fuse/dir.c

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/dir.c`
- Purpose: directory/dentry/inode-attribute side of FUSE VFS integration. It handles lookup/revalidation, create/unlink/rename/link/symlink/mkdir/tmpfile flows, permission/getattr/setattr, dentry timeout management, and symlink readlink behavior.
- Important symbols/config:
  - `allow_sys_admin_access` module param lets init-userns `CAP_SYS_ADMIN` bypass the usual `allow_other` gate in `fuse_allow_current_process()`.
  - `inval_wq` module param enables periodic stale-dentry invalidation; dentries are indexed in `dentry_hash[]` RB trees via `struct fuse_dentry`.
  - `fuse_dentry_operations` wires `.d_revalidate`, `.d_delete`, `.d_init`, `.d_release`, `.d_automount`.
  - `fuse_dir_inode_operations`, `fuse_common_inode_operations`, `fuse_symlink_inode_operations`, `fuse_dir_operations`, and `fuse_symlink_aops` install the VFS entry points.
- Dependencies:
  - Core request path uses helpers from `fuse_i.h`: `fuse_simple_request()`, `fuse_simple_idmap_request()`, `fuse_iget()`, `fuse_change_attributes()`, `fuse_update_attributes()`, `fuse_queue_forget()`, `fuse_flush_times()`, DAX helpers, ACL/xattr/fileattr hooks.
  - Depends heavily on Linux VFS helpers such as `d_splice_alias()`, `d_invalidate()`, `generic_permission()`, `generic_fillattr()`, `finish_open()`, `truncate_pagecache()`, and idmapped mount conversions.
- Integration role:
  - Lookup path is `fuse_lookup_name()` -> `fuse_lookup()` -> dentry timeout/epoch management; revalidation uses `FUSE_LOOKUP` again when entry timeout or special lookup flags demand it.
  - Create path can be atomic (`fuse_create_open()`) or split fallback (`fuse_mknod()`/`fuse_create()`), and augments create requests with security context / supplementary groups through `get_create_ext()`.
  - Attribute freshness is split between dentry timeout (`d_fsdata->time`) and inode timeout (`fi->i_time`), with server-driven invalidation support through `fuse_reverse_inval_entry()`.
  - Submount support is exposed via `fuse_dentry_automount()` and `S_AUTOMOUNT`-aware lookup checks.
- Risks:
  - Correctness is highly timeout/epoch sensitive: stale dentries, interrupted rename/unlink, and races around `DCACHE_OP_DELETE` are tolerated as cache inconsistencies, not strict serialization.
  - `fuse_do_setattr()` mixes truncation, writeback-cache trust, DAX fault blocking, and `FUSE_I_SIZE_UNSTABLE`; this is a major state machine and easy place for regressions.
  - Security behavior depends on negotiated flags (`default_permissions`, `handle_killpriv_v2`, `init_security`, `create_supp_group`) and mount policy; wrong combinations change whether checks happen in-kernel or in userspace.
- Study notes:
  - Track three freshness mechanisms separately: `fc->epoch` for global invalidation, `dentry->d_time` for lookup validity, `fi->i_time`/`fi->inval_mask` for inode attrs.
  - Creation and setattr paths are the main idmapped-mount touchpoints.
  - Readdir-plus hints are carried in inode state bits `FUSE_I_INIT_RDPLUS` and `FUSE_I_ADVISE_RDPLUS`.
