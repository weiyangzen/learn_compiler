# Research: sources/bpf-next/fs/dax.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/dax.c`
- Purpose: core filesystem DAX implementation for xarray-backed DAX entries, fault handling, direct I/O, writeback, truncate/unshare/zero helpers, and layout breakage around persistent memory mappings.
- Important structures/symbols: DAX entry encoding bits (`DAX_LOCKED`, `DAX_PMD`, `DAX_ZERO_PAGE`, `DAX_EMPTY`), wait-table machinery, `grab_mapping_entry()`, `dax_iomap_rw()`, `dax_iomap_fault()`, `dax_writeback_mapping_range()`, `dax_break_layout()`, `dax_zero_range()`, `dax_file_unshare()`, `dax_dedupe_file_range_compare()`.
- Entry model: DAX uses XArray value entries instead of pages. Entries may be empty, zero-page backed, PTE-sized, or PMD-sized, and are explicitly lockable with waitqueue-based wakeups keyed by mapping/index.
- Fault/I/O path: iomap-driven helpers resolve storage, optionally CoW/copy-around shared extents, insert PTE/PMD mappings, support synchronous faults requiring fsync-before-insert, and perform direct persistent-memory read/write without page cache.
- Writeback/layout: dirty/to-write tags are stored in the xarray; writeback write-protects mappings, flushes persistent memory, then clears marks. Layout-breaking scans for pinned pages, waits for idleness, then invalidates DAX entries.
- Folio handling: DAX reuses `struct folio` for physical backing and has custom shared-folio semantics (`mapping == NULL && share != 0`), plus compound-folio order reset/init logic for PMD-sized entries.
- Dependencies: xarray, iomap, mm fault APIs, DAX device direct-access operations, reverse mapping, page-table helpers, persistent-memory flush/copy primitives, tracepoints.
- Risks/study notes: concurrency is the dominant complexity: xarray entry locks, waitqueues, and PMD/PTE downgrade rules must stay consistent. Many helpers return xarray “internal entries” encoded as VM fault codes rather than `ERR_PTR`s. Shared/COW and hole/zero-page paths are highly stateful and worth tracing separately when studying behavior.
