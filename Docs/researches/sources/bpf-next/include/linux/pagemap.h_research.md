# Research: sources/bpf-next/include/linux/pagemap.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pagemap.h`
Purpose: core page-cache / folio API surface for `address_space`, spanning invalidation, writeback/error reporting, folio allocation/lookup, locking, readahead, and offset helpers. Important symbols include `mapping_flags`, `FGP_*` / `fgf_t`, folio order helpers (`mapping_set_folio_order_range()`, `mapping_large_folio_support()`), lookup helpers (`__filemap_get_folio*`, `pagecache_get_page()`), and readahead state (`struct readahead_control`). Dependencies are broad MM/VFS internals (`mm.h`, `fs.h`, xarray-backed `mapping->i_pages`, folio/page APIs, errseq, THP/NUMA config gates); integration role is “glue header” used by filesystems, writeback, reclaim, faults, and buffered/direct I/O coordination. Risks/study notes: many helpers are explicitly non-atomic or require inactive inode / held locks; config gates materially change behavior (`CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_READ_ONLY_THP_FOR_FS`, `CONFIG_NUMA`, `CONFIG_MIGRATION`); the header also preserves legacy page APIs beside newer folio APIs, so call-site semantics and refcount/lock expectations need close reading.
