# Research: sources/bpf-next/fs/gfs2/inode.h

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/inode.h`
- Purpose: inode-facing helper declarations and small inlines shared across GFS2.
- Important symbols: `gfs2_is_stuffed`, `gfs2_is_jdata`, `gfs2_is_ordered`, `gfs2_is_writeback`, block accounting helpers `gfs2_set/get/add_inode_blocks`, `gfs2_check_inum`, `gfs2_inum_out`, `gfs2_check_internal_file_size`, and declarations for inode lookup, permission, fileattr, seek, aops setup, and exported file-operations objects.
- Configuration: `CONFIG_GFS2_FS_LOCKING_DLM` selects between distributed-lock fops (`gfs2_file_fops`, `gfs2_dir_fops`) and local-only aliases to `*_nolock`; `gfs2_localflocks()` reflects that choice.
- Dependencies: includes VFS/mm headers plus `util.h`; works with struct types from `incore.h` transitively.
- Integration role: this header exposes the inode/file API surface used by other GFS2 source files and centralizes small semantic helpers for stuffed files, journaled data, and block-count translation.
- Risks: low-level helpers here directly encode on-disk/block-accounting assumptions, especially the `i_blocks` shift conversions and stuffed/jdata checks.
- Study notes: the inline helpers are heavily used in `file.c`, `glops.c`, and `inode.c`; understanding them clarifies many conditionals without reopening on-disk format code.
