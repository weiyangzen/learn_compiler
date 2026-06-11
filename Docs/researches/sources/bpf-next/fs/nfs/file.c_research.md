# Research: sources/bpf-next/fs/nfs/file.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/file.c`
- Purpose: primary regular-file VFS implementation for NFS, covering open/read/write/mmap/fsync/locking/page-cache aops/swap activation.
- Important symbols: `nfs_file_operations`, `nfs_file_aops`, `nfs_check_flags()`, `nfs_file_read()`, `nfs_file_write()`, `nfs_write_begin()/nfs_write_end()`, `nfs_file_fsync()`, `nfs_lock()/nfs_flock()`, `nfs_swap_activate()/deactivate()`.
- Direct vs cached I/O: `nfs_check_flags()` forbids `O_APPEND|O_DIRECT`; `nfs_file_read()`/`nfs_file_write()` dispatch direct I/O to `direct.c` and otherwise use generic buffered helpers after NFS-specific revalidation/start-end I/O gating.
- Buffered write path: `nfs_write_begin()` may force read-modify-write when page state/layout requires it; `nfs_write_end()` zero-fills uncovered regions, updates the folio via `nfs_update_folio()`, and tracks write IO/statistics.
- Page-cache integration: address-space ops cover read/readahead/writepages, folio invalidation/release/launder, migration, swap I/O, and dirty/writeback heuristics for NFS private/commit state.
- mmap/write-fault path: `nfs_vm_page_mkwrite()` waits for private state/writeback, flushes incompatible state, and updates the folio before allowing shared writable mappings to dirty it.
- Locking semantics: `nfs_lock()`/`nfs_flock()` integrate local-vs-remote lock policy, flush/sync before lock transitions, and use lock operations as cache coherency points by zapping/revalidating mappings when needed.
- Dependencies/integration: generic VFS/filemap helpers, NFS writeback/revalidation/delegation code, pNFS sync hooks, direct-I/O code, fscache, RPC client swap hooks.
- Risks/study notes: many paths rely on precise invalidation and writeback sequencing. Good study anchors are `nfs_file_write()` for buffered write policy and `nfs_write_begin()/nfs_write_end()` for folio lifecycle.
