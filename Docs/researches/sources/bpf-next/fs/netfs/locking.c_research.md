# Research: sources/bpf-next/fs/netfs/locking.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/locking.c`
Purpose: serialized coordination between buffered I/O and `O_DIRECT` on netfs inodes using `inode->i_rwsem` and the `NETFS_ICTX_ODIRECT` flag. Important symbols: `netfs_start_io_read()/end_io_read()`, `netfs_start_io_write()/end_io_write()`, `netfs_start_io_direct()/end_io_direct()`, plus internal helpers to block direct or buffered paths. Dependencies/integration: wraps VFS inode DIO counters and pagecache flushing/unmapping behavior. Risk: correctness depends on lock-mode transitions (`down_read` -> slowpath write lock -> downgrade) and on all I/O callers honoring these wrappers consistently.
