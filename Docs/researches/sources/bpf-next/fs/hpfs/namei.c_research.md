# Research: sources/bpf-next/fs/hpfs/namei.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/namei.c`
- Purpose: namespace mutation operations for HPFS: create, mkdir, mknod, symlink, unlink, rmdir, rename, and symlink pagecache reads.
- Important symbols: `hpfs_update_directory_times()`, `hpfs_mkdir()`, `hpfs_create()`, `hpfs_mknod()`, `hpfs_symlink()`, `hpfs_unlink()`, `hpfs_rmdir()`, `hpfs_symlink_read_folio()`, `hpfs_rename()`, and exported `hpfs_dir_iops`, `hpfs_symlink_aops`.
- Dependencies: directory-tree mutation in `dnode.c`, fnode/dnode allocation, EA writing for symlinks and device metadata, and inode writeback helpers.
- Integration role: VFS mutation entrypoints that assemble new fnodes/dirents and keep parent directory metadata updated.
- Risks/study notes: many operations preallocate on-disk structures before inserting directory entries, then manually unwind on failure. Special files and symlinks require writable-EA support (`sb_eas >= 2`), so feature availability depends on mount configuration as well as code paths.
