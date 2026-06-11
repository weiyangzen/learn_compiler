# Research: sources/bpf-next/fs/ext2/file.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/file.c`
- Regular-file operations layer: buffered IO, direct IO, DAX IO/fault paths, fsync, mmap setup, and file open/release behavior.
- Important symbols: `ext2_file_operations`, `ext2_file_inode_operations`, `ext2_dio_read_iter()`, `ext2_dio_write_iter()`, `ext2_dax_*` paths, `ext2_fsync()`, `ext2_release_file()`.
- Dependencies/integration: uses `ext2_iomap_ops` from `inode.c`, quota/xattr/ACL hooks, DAX/iomap infrastructure, tracepoints from `trace.h`, and reservation cleanup from `balloc.c`.
- Risks/study notes: direct-IO write path can fall back to buffered IO on `-ENOTBLK`; DAX and DIO both have careful file-size update logic to avoid stale-data exposure; release path discards block reservations only for writers.
