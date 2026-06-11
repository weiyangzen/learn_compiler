# Research: sources/bpf-next/fs/ceph/io.h

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/io.h`
- Purpose: public prototypes for CephFS I/O-mode transition helpers.
- Important symbols:
  - `ceph_start_io_read`, `ceph_end_io_read`
  - `ceph_start_io_write`, `ceph_end_io_write`
  - `ceph_start_io_direct`, `ceph_end_io_direct`
- Configuration and ABI notes:
  - `__must_check` on the start functions matters: callers are expected to handle interruptible lock acquisition failures.
- Dependencies:
  - Minimal header surface; only needs `linux/compiler_attributes.h` and forward visibility of `struct inode` through includers.
- Integration role:
  - Small but important contract boundary: any CephFS code that wants buffered/direct exclusion should come through these helpers instead of manipulating `i_rwsem`/`CEPH_I_ODIRECT` ad hoc.
- Risks:
  - No inline documentation in the header, so the behavioral contract lives in `io.c`; misuse by callers is easy if they do not pair start/end correctly.
- Study notes:
  - Treat this header as the API summary for the buffered-vs-direct locking model.
