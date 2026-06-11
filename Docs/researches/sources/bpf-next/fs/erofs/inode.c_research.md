# Research: sources/bpf-next/fs/erofs/inode.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/inode.c`
- Purpose: inode parsing from on-disk metadata, VFS inode setup, iget plumbing, getattr, and simple ioctls.
- Important symbols: `erofs_read_inode()`, `erofs_fill_inode()`, `erofs_iget()`, `erofs_getattr()`, `erofs_ioctl()`, and inode-op tables (`erofs_generic_iops`, `erofs_symlink_iops`, `erofs_fast_symlink_iops`).
- Dependencies/integration: consumes `erofs_fs.h` inode formats, xattr helpers, share-inode support, and `erofs_get_aops()` from `internal.h`. Fast symlink handling depends on inline data bounds inside the inode block.
- Risks: extended inodes may cross a block boundary, requiring manual copy/continuation reads. Many format checks reject unsupported layouts/flags with `-EOPNOTSUPP` or `-EFSCORRUPTED`. DAX is enabled only for specific datalayouts.
- Study notes: `nid` is the true internal inode identifier; `i_ino` is a squashed representation for VFS. Compressed/uncompressed/chunked data layouts diverge early in inode parsing.
