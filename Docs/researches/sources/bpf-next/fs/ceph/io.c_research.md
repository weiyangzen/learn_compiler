# Research: sources/bpf-next/fs/ceph/io.c

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/io.c`
- Purpose: serialization layer between buffered I/O and direct I/O on Ceph inodes, implemented with `inode->i_rwsem` plus the `CEPH_I_ODIRECT` inode flag.
- Important symbols:
  - Buffered path: `ceph_start_io_read`, `ceph_end_io_read`, `ceph_start_io_write`, `ceph_end_io_write`.
  - Direct path: `ceph_start_io_direct`, `ceph_end_io_direct`.
  - Internal transitions: `ceph_block_o_direct` clears `CEPH_I_ODIRECT` and waits for active DIO; `ceph_block_buffered` sets it and flushes buffered state with `filemap_write_and_wait`.
- Dependencies:
  - VFS inode locking (`i_rwsem`), DIO wait (`inode_dio_wait`), page cache writeback, and Ceph-private `i_ceph_lock` / `i_ceph_flags`.
- Integration role:
  - Acts as a narrow policy fence for callers elsewhere in CephFS: buffered readers/writers and O_DIRECT users can coordinate without each call site reimplementing the barrier rules.
- Risks:
  - Correctness depends on the memory barriers around atomic flag changes; this file is synchronization-sensitive even though the logic is short.
  - `ceph_block_buffered` only flushes and comments `FIXME: unmap_mapping_range?`, so buffered/direct transition semantics are intentionally conservative but may still deserve review for mmap interactions.
- Study notes:
  - The optimistic shared-lock fast path followed by exclusive-lock slow path is the core pattern here.
  - Compare read vs direct start functions: they are mirror images around the `CEPH_I_ODIRECT` bit.
