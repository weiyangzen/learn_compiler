# Research: sources/bpf-next/fs/orangefs/file.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/file.c`
- Purpose: regular-file VFS operations, direct/shared-memory I/O submission, page-cache revalidation, mmap faulting, fsync, flush, and advisory lock support.
- Important symbols: `wait_for_direct_io()`, `orangefs_revalidate_mapping()`, `orangefs_file_read_iter()`, `orangefs_file_write_iter()`, `orangefs_fault()`, `orangefs_file_mmap_prepare()`, `orangefs_fsync()`, `orangefs_lock()`, `orangefs_file_operations`.
- Dependencies: OrangeFS op scheduler, bufmap shared memory copy helpers, page cache/MM helpers, `orangefs_inode_getattr()`, `orangefs_cancel_op_in_progress()`, and feature flag `ORANGEFS_FEATURE_READAHEAD`.
- Integration role: data-path bridge from VFS iterators and mmap into userspace-daemon I/O requests. It also hides OrangeFS’s lack of server-side open semantics by overriding request credentials to root when the VFS has already authorized access.
- Risks: retry-after-purge logic for shared memory is complex; EINTR handling intentionally returns partial writes in some states; cached mapping invalidation is time-based and synchronized with a custom bitlock; `flush()` intentionally omits server fsync on close.
- Study notes: `wait_for_direct_io()` is the key path. It allocates a bufmap slot, copies write data in, issues `service_operation()`, retries on client restart, and copies read data back out.
