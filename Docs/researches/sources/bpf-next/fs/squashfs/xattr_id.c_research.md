# Research: sources/bpf-next/fs/squashfs/xattr_id.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/xattr_id.c`
- Purpose: translates inode xattr IDs into actual xattr-table locations and sizes; reads the xattr-ID index table.
- Important symbols: `squashfs_xattr_lookup()` and `squashfs_read_xattr_id_table()`.
- Dependencies: metadata cache, xattr table pointers in `squashfs_sb_info`.
- Integration role: used by `inode.c` during inode materialization to populate xattr metadata, which `xattr.c` later consumes.
- Risks: mount-time validation is strict because a bad xattr-ID table would corrupt all later xattr traversals.
- Study notes: unlike id/fragment/inode lookup tables, xattr indexing starts with a small header struct that points to the real xattr table and counts IDs.
