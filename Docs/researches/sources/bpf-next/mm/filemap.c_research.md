# Research: sources/bpf-next/mm/filemap.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/filemap.c`
Purpose: core page-cache / buffered I/O / mmap fault implementation for generic filesystems. This is a central MM/VFS integration file covering folio lifecycle, writeback coordination, lookup, read/write paths, and file-backed faults.

Important symbols/configuration:
- Page-cache insertion/removal: `__filemap_add_folio`, `filemap_add_folio`, `__filemap_remove_folio`, `filemap_remove_folio`, batch variants.
- Writeback/error handling: `filemap_fdatawrite*`, `filemap_fdatawait*`, `file_check_and_advance_wb_err`, `__filemap_set_wb_err`.
- Read path: `filemap_read`, `filemap_get_pages`, `filemap_update_page`, `generic_file_read_iter`, readahead helpers.
- Write path: `generic_perform_write`, `generic_file_direct_write`, `__generic_file_write_iter`, `generic_file_write_iter`.
- Fault/mmap path under `CONFIG_MMU`: `filemap_fault`, `filemap_map_pages`, `filemap_page_mkwrite`, `generic_file_vm_ops`.
- Compatibility/syscall-adjacent helpers: `mapping_seek_hole_data`, `filemap_invalidate_inode`, optional `cachestat(2)` support.

Dependencies/integration:
- Deeply integrated with xarray page cache (`i_pages`), folio APIs, writeback, readahead, memcg charging, invalidate locks, mmap fault machinery, shmem/swap exceptional entries, and address_space ops (`read_folio`, `write_begin/end`, `direct_IO`, `release_folio`, etc.).
- Exports a large set of symbols used broadly across filesystems and MM.

Risks:
- Locking is intricate; the top-of-file lock-order comment is essential context.
- Many paths are RCU + speculative-refcount based; removal/addition correctness depends on xarray protocol and folio lifetime rules.
- Fault/read/write paths contain many fallback states (`AOP_TRUNCATED_PAGE`, `-EAGAIN`, async waitqueue, DIO fallback) that are easy to regress.
- Large-folio handling, partial uptodate logic, and mmap fault-around behavior are all subtle and size-sensitive.

Study notes:
- Good study slices:
  - folio wait/wake protocol: `folio_wait_bit_common()` + `wake_page_function()`
  - page-cache lookup/creation: `filemap_get_entry()` and `__filemap_get_folio_mpol()`
  - buffered read path: `filemap_get_pages()` -> `filemap_read()`
  - mmap fault path: `filemap_fault()` + `filemap_map_pages()`
- Exceptional xarray entries matter throughout: shadow entries, shmem swap entries, DAX markers.
- This file is effectively the generic file-backed cache/mmap state machine.
