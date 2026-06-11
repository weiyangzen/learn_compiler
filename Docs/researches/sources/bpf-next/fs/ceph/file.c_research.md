# Research: sources/bpf-next/fs/ceph/file.c

Source group: `group-003553-fe65cad75877`
Grouped report: `Docs/researches/groups/group-003553-fe65cad75877_research.md`

## `sources/bpf-next/fs/ceph/file.c`
Purpose: CephFS regular-file operations: open/release, buffered/direct/synchronous I/O, async OSD completion handling, fallocate hole punching, and copy-offload via OSD `copy-from`.

Important symbols/configuration:
- Metrics/subvolume accounting:
  - `ceph_record_subvolume_io()` records per-subvolume I/O latencies/bytes.
  - Read/write/copy paths update `struct ceph_client_metric`.
- Open/init:
  - `ceph_flags_sys2wire()` maps Linux open flags to Ceph wire flags.
  - `prepare_open_request()` prepares `OPEN`/`CREATE` MDS requests.
  - `ceph_init_file_info()` / `ceph_init_file()` allocate per-file/per-dir state and manage fmode refs.
  - `ceph_renew_caps()` reacquires caps after session loss.
  - `ceph_open()` fast-paths when existing caps suffice, otherwise sends MDS open.
- Async create:
  - `try_prep_async_create()` requires delegated inode numbers, cached layout, correct caps, and complete/leased dentry state.
  - `restore_deleg_ino()`, `wake_async_create_waiters()`.
  - `ceph_async_create_cb()` handles async MDS completion.
  - `ceph_finish_async_create()` synthesizes local inode state before server completion fully lands.
  - `ceph_atomic_open()` combines lookup/create/open and optionally uses async create.
- Read paths:
  - `__ceph_sync_read()` / `ceph_sync_read()` perform synchronous OSD reads, sparse-read handling, decryption, hole zeroing, EOF retry bookkeeping.
  - `ceph_read_iter()` chooses buffered cache read vs sync/direct path based on caps, flags, inline data, and retries.
  - `ceph_splice_read()` mirrors buffered-read cap logic for splice.
- Write paths:
  - `ceph_direct_read_write()` handles direct I/O with bvec pinning, optional async completion, OSD request splitting, sparse reads for direct read.
  - `ceph_sync_write()` performs synchronous writes, including fscrypt read-modify-write on partial crypto blocks and assert-version retry.
  - `ceph_write_iter()` arbitrates buffered vs sync/direct writes, snap-context retries on `-EOLDSNAPC`, dirty-cap marking, and sync behavior near full pools.
- Async OSD I/O:
  - `struct ceph_aio_request`, `struct ceph_aio_work`.
  - `ceph_aio_complete_req()`, `ceph_aio_complete()`, `ceph_aio_retry_work()` manage multi-request completion and old-snap-context retries.
- Other operations:
  - `ceph_release()`, `ceph_llseek()`.
  - Hole punch: `ceph_zero_partial_page()`, `ceph_zero_pagecache_range()`, `ceph_zero_partial_object()`, `ceph_zero_objects()`, `ceph_fallocate()`.
  - Copy offload: `get_rd_wr_caps()`, `is_file_size_ok()`, `ceph_alloc_copyfrom_request()`, `ceph_do_objects_copy()`, `__ceph_copy_file_range()`, `ceph_copy_file_range()`.
  - Ops table: `ceph_file_fops`.

Dependencies:
- Ceph MDS caps/open/create protocol.
- Ceph OSD request machinery, file layout/object mapping, snap contexts.
- Fscrypt block alignment and encryption/decryption helpers.
- Linux page cache, direct I/O, splice, inode versioning, writeback, fallocate, and VFS copy-range plumbing.

Integration role:
- Main CephFS data plane between VFS syscalls and OSD object I/O.
- Uses MDS-issued caps to decide when local buffered I/O is coherent versus when synchronous/direct OSD paths are required.
- Connects data I/O accounting to both generic client metrics and CephFS subvolume metrics.

Risks:
- Multiple I/O modes mean many correctness boundaries: buffered vs sync/direct, snap-context retries, inline-data fallback, sparse reads, and fscrypt alignment.
- Async create locally fabricates inode state before final callback; failure handling must shut down or wake waiters correctly.
- Direct I/O async completion spans pinned user pages/bvec lifetime and delayed error propagation.
- Copy offload is intentionally narrow: same cluster, compatible layout, no encryption, full-object aligned copies; otherwise it falls back.

Study notes:
- The cap model is central: most read/write mode choices are driven by what caps are currently held.
- Fscrypt support materially changes both read and write paths, especially partial-block writes.
- `copy_file_range` optimization is object-level, not generic byte-range cloning; layout constraints are explicit and strict.
