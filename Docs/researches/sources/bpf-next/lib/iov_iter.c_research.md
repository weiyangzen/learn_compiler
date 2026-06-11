# Research: sources/bpf-next/lib/iov_iter.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/iov_iter.c`
- Purpose: core implementation of `struct iov_iter`: copying to/from diverse backing stores, advancing/reverting state, page extraction/pinning, and importing user iovecs.
- Important symbols/config: major exported APIs include `iov_iter_init`, `_copy_to_iter`, `_copy_from_iter`, `copy_page_*`, `iov_iter_advance/revert`, `iov_iter_*vec/*folio_queue/*xarray/*discard`, `iov_iter_get_pages*`, `iov_iter_extract_pages`, `iov_iter_extract_bvecs`, `import_iovec`, `import_ubuf`; `CONFIG_ARCH_HAS_COPY_MC` and `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE` add machine-check and cache-flush variants.
- Dependencies: heavy use of iterator-type predicates/macros from `linux/iov_iter.h`, usercopy/fault APIs, page/folio/xarray APIs, GUP/pin-user-pages, kmap local mapping, scatter-gather and block-layer types.
- Integration role: foundational plumbing for filesystems, networking, block, splice, DAX/pmem, and syscall import paths that operate on heterogeneous I/O buffers.
- Risks: many paths mutate iterator state on partial progress; callers must understand direction (`data_source`) semantics. Extraction APIs mix refs, pins, or neither depending on iterator type, so cleanup rules differ. Several helpers assume non-empty iterators and `BUG()` on impossible rewinds.
- Study notes: `iterate_and_advance()` is the central abstraction even though its definition is elsewhere; this file mainly supplies per-backend copy callbacks and iterator-type-specific state transitions.
