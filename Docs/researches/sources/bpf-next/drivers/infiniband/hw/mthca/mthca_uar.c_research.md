# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_uar.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_uar.c`
- Purpose: manages user access region allocation and its associated kernel doorbell-table initialization.
- Important symbols: `mthca_uar_alloc/free`, `mthca_init_uar_table`, `mthca_cleanup_uar_table`; `uar->pfn` is derived from PCI BAR2 PFN plus allocated index.
- Dependencies: generic allocator and DB-table init/cleanup from memfree support.
- Integration role: used by provider ucontext setup and internal `driver_uar` usage; doorbell subsystem lifetime is tied to UAR table lifetime.
- Risks: reserves `reserved_uars + 1`, implying one extra UAR is held back for kernel/driver use; callers must free consistently since no leak checking exists.
- Study notes: this file is intentionally small because most complexity of UAR-backed doorbells lives in `mthca_memfree.c`.
