# Research: sources/bpf-next/fs/squashfs/squashfs_fs_i.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/squashfs_fs_i.h`
- Purpose: private inode extension structure.
- Important symbols: `struct squashfs_inode_info` fields for start/offset/xattr metadata plus a union for file-fragment vs directory-index state; inline `squashfs_i()`.
- Dependencies: embeds `struct inode`.
- Integration role: all SquashFS inode operations use this to carry parsed on-disk state into later file/dir/xattr paths.
- Risks: the union means regular-file and directory interpretations are exclusive; callers must respect inode type.
- Study notes: `start`/`offset` are overloaded across file, directory, and symlink contexts.
