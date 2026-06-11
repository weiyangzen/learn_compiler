# Research: sources/bpf-next/fs/afs/dir.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/dir.c`
- **Purpose:** Main AFS directory implementation: VFS hooks for lookup/create/unlink/link/symlink/mkdir/rmdir/rename, directory iteration, dentry revalidation, and single-blob directory/symlink reads.
- **Key symbols:** `afs_dir_file_operations`, `afs_dir_inode_operations`, `afs_fs_dentry_operations`, `afs_read_dir()`, `afs_dir_iterate_block()`, `afs_do_lookup()`, `afs_lookup_atsys()`, `afs_single_writepages()`. `dentry->d_fsdata` is used as a cached directory data-version marker.
- **Dependencies/integration:** Heavily coupled to `inode.c` vnode state, `dir_search.c` hashed lookup, `dir_edit.c` local cache mutation, `dir_silly.c` unlink/rename corner cases, `fs_operation.c` operation lifecycle, and RPC stubs such as `afs_fs_inline_bulk_status()` / `afs_fs_fetch_status()`.
- **Risks/study notes:** Directory content is treated as an atomic download guarded by `validate_lock`; many paths retry on `-ESTALE`. Readdir/lookup overload `dir_emit()` `dtype` to pass AFS uniquifiers into lookup actors, so directory iteration logic doubles as an internal search transport. Rename/unlink correctness depends on careful `d_fsdata`, callback, and local dir-cache edit ordering.
