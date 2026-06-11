# Research: sources/bpf-next/fs/squashfs/inode.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/inode.c`
- Purpose: inode instantiation from on-disk SquashFS inode formats.
- Important symbols: `squashfs_new_inode()` fills common VFS metadata; `squashfs_iget()` wraps `iget_locked`; `squashfs_read_inode()` parses all inode variants and wires VFS ops/state.
- Dependencies: metadata cache, ID table, fragment lookup, xattr lookup, inode-private storage, file/dir/symlink ops.
- Integration role: central translation layer from SquashFS ABI structs to live VFS inodes, used at mount for root and later for lookups/export.
- Risks: large switch over many inode types; multiple sanity checks guard corrupt images (zero inode number, impossible fragment alignment, oversize symlink, bad type). Missing or wrong xattr table state changes block accounting.
- Study notes: the on-disk inode number used by VFS (`i_ino`) is distinct from the 48-bit `<block,offset>` inode locator used internally.
