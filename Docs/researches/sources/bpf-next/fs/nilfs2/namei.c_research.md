# Research: sources/bpf-next/fs/nilfs2/namei.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/namei.c`
- Purpose: implements pathname and directory-entry operations for NILFS, plus export/filehandle support for NFS-style lookup.
- Important symbols: `nilfs_lookup`, `nilfs_create`, `nilfs_mknod`, `nilfs_symlink`, `nilfs_link`, `nilfs_mkdir`, `nilfs_unlink`, `nilfs_rmdir`, `nilfs_rename`; `nilfs_add_nondir()` centralizes link creation plus cleanup on failure.
- Transaction model: every mutating operation wraps work in `nilfs_transaction_begin()` / `commit()` / `abort()`, so namespace changes are serialized against the segment constructor.
- Dependencies: directory primitives from `dir.c` (`nilfs_add_link`, `nilfs_find_entry`, `nilfs_delete_entry`, `nilfs_empty_dir`, `nilfs_set_link`), inode creation/loading from `inode.c`, pagecache symlink helpers, and root-aware `nilfs_iget`.
- Integration role: binds VFS inode operations tables (`nilfs_dir_inode_operations`, `nilfs_special_inode_operations`, `nilfs_symlink_inode_operations`) and export operations (`nilfs_export_ops`) to NILFS-specific persistence semantics.
- Risks: link-count handling is delicate in `mkdir`, `link`, `unlink`, and `rename`; cross-directory rename must update `..` via `nilfs_dotdot`; lookup treats `ERR_PTR(-ESTALE)` from `nilfs_iget` as on-disk corruption and escalates to `-EIO`.
- Study notes: file handles encode checkpoint/root identity through `struct nilfs_fid` by storing `cno`, so exported dentries are snapshot-aware rather than only inode-number based.
