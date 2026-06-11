# Research: sources/bpf-next/fs/ntfs/namei.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/namei.c`
Purpose: directory inode operations: lookup, create, unlink, mkdir/rmdir, link, rename, symlink, mknod, and NFS export parent lookup.

Important symbols:
- Name validation: `ntfs_check_bad_char()`, `ntfs_check_bad_windows_name()`.
- Lookup flow: `ntfs_lookup()` handles exact/case-insensitive/DOS-name cases and resolves aliases via `d_add_ci()`.
- Creation/deletion/linking: `__ntfs_create()`, `ntfs_delete()`, `__ntfs_link()`.
- VFS entry points: `ntfs_create`, `ntfs_unlink`, `ntfs_mkdir`, `ntfs_rmdir`, `ntfs_rename`, `ntfs_symlink`, `ntfs_mknod`, `ntfs_link`.
- Export support: `ntfs_get_parent()`, `ntfs_fh_to_dentry()`, `ntfs_fh_to_parent()`.

Dependencies:
- Pulls in index, reparse, object ID, EA, timestamp, ACL/exportfs, and MFT mapping/allocation helpers.
- Relies on `ntfs_attr_add/remove/lookup`, `ntfs_index_add_filename/remove`, `ntfs_iget`, and VFS inode/dentry APIs.

Integration role:
- This is the user-visible namespace layer. It assembles NTFS attributes (`STANDARD_INFORMATION`, `FILE_NAME`, `DATA`, `INDEX_ROOT`, security descriptor, reparse/EA data) into filesystem objects and keeps directory indexes and MFT link counts synchronized.

Risks:
- Error unwinding in `__ntfs_create()` is intricate: SD/data/reparse/index/MFT allocation rollback spans multiple metadata objects.
- Lock ordering is important and encoded with nested lock classes; rename/delete paths coordinate multiple `mrec_lock`s and may interact with writeback/state bits like `I_CREATING`.
- `ntfs_link()` frees `uname` with `kfree()` while other conversion call sites release similar buffers with `kmem_cache_free(ntfs_name_cache, ...)`; this asymmetry is worth verifying.
- `ntfs_delete()` has DOS/WIN32 multi-name removal logic that depends on repeated attribute scans; correctness depends on namespace ordering and directory match checks.

Study notes:
- For create path study: `__ntfs_create()` is the key orchestration point.
- For delete/rename semantics, read `ntfs_delete()` together with `ntfs_index_remove()` and MFT link count updates.
- The code explicitly supports WSL symlinks/special files through reparse points plus EAs.
