# Research: sources/bpf-next/fs/squashfs/export.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/export.c`
- Purpose: NFS/exportfs support through inode-number to on-disk-location lookup tables.
- Important symbols: `squashfs_inode_lookup()`, `squashfs_export_iget()`, `squashfs_fh_to_dentry()`, `squashfs_fh_to_parent()`, `squashfs_get_parent()`, and `squashfs_read_inode_lookup_table()`.
- Dependencies: exportfs, dcache aliasing, `squashfs_iget()`, metadata-table reads.
- Integration role: mounted only when the filesystem image includes a lookup table; `super.c` installs `sb->s_export_op`.
- Risks: lookup-table sanity checks are strict and required for safe random inode resolution from file handles.
- Study notes: unlike ordinary pathname traversal, export resolution cannot rely on directory-encoded inode locations, hence the extra table.
