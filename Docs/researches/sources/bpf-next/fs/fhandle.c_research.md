# Research: sources/bpf-next/fs/fhandle.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/fhandle.c`
- Purpose: implements `name_to_handle_at()` and `open_by_handle_at()` plus helpers that translate VFS paths to exportfs file handles and back.
- Important symbols: `do_sys_name_to_handle()`, `handle_to_path()`, `do_handle_to_path()`, `may_decode_fh()`, `get_path_anchor()`, `vfs_dentry_acceptable()`, `file_open_handle()`. Flag plumbing centers on `AT_HANDLE_FID`, `AT_HANDLE_CONNECTABLE`, `AT_HANDLE_MNT_ID_UNIQUE`, `EXPORT_FH_*`, and user-visible `FILEID_*` bits.
- Dependencies/integration: tightly coupled to `exportfs` encode/decode callbacks, mount identity (`mnt_id` vs `mnt_id_unique`), namespace roots (`pidfs`, `nsfs`), capability checks, and filesystem-specific `s_export_op->permission/open`.
- Risks: many permission paths are capability- and namespace-sensitive; connectable handles require connected dentries and subtree accessibility; decode accepts only bounded handle sizes and strips user flags before filesystem decode; error mapping intentionally translates historical `FILEID_INVALID`/`-ENOSPC` behavior to `-EOVERFLOW`.
- Study notes: the decode path distinguishes “can mount filesystem” from “can bind-mount subtree” and uses `HANDLE_CHECK_SUBTREE`/`HANDLE_CHECK_PERMS` to approximate reachability without full rename exclusion.
