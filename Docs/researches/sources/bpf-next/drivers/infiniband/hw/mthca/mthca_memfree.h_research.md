# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_memfree.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_memfree.h`
- Purpose: header for memfree/ICM abstractions, object-table paging, iterator helpers, and doorbell-table definitions.
- Important symbols: `MTHCA_ICM_CHUNK_LEN`, `MTHCA_ICM_PAGE_SIZE`, `MTHCA_DB_REC_PER_PAGE`; `struct mthca_icm`, `mthca_icm_chunk`, `mthca_icm_table`; iterator helpers `mthca_icm_first/last/next/addr/size`; doorbell types in `enum mthca_db_type`.
- Dependencies: list/mutex primitives plus external `struct mthca_dev` and UAR types.
- Integration role: shared ABI between memory-management code and higher-level MR/QP/SRQ/UAR/provider code.
- Risks: layout macros assume small chunk metadata footprint; iterator walks DMA SG entries (`nsg`), so callers must understand mapping granularity vs logical page count.
- Study notes: `struct mthca_icm_table` is a flexible-array container with `__counted_by(num_icm)`, making chunk-count correctness important.
