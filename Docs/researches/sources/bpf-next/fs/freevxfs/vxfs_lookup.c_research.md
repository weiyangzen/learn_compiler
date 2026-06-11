# Research: sources/bpf-next/fs/freevxfs/vxfs_lookup.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_lookup.c`
- Purpose: VxFS directory lookup and iteration implementation.
- Important symbols: `vxfs_lookup()`, `vxfs_readdir()`, `vxfs_find_entry()`, `vxfs_inode_by_name()`, `vxfs_dir_inode_ops`, `vxfs_dir_operations`.
- Dependencies/integration: relies on `vxfs_dir.h` record formats, page reads from `vxfs_get_page()`, inode instantiation via `vxfs_iget()`, and generic VFS directory emit helpers.
- Risks: directory parsing trusts on-disk `d_reclen` and block-header overhead; filename limit is enforced against `VXFS_NAMELEN`; file types emitted for entries are mostly `DT_UNKNOWN`, so type resolution is deferred to inode lookup.
- Study notes: `.` is synthesized, `..` comes from `vii_dotdot`, and directory contents are scanned linearly rather than via the on-disk hash chains.
