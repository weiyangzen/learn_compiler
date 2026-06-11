# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mr.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mr.c`
- Purpose: RXE memory-region implementation, including user/DMA/fast MR setup, SG page mapping, data copy, persistent-memory flush, atomic operations, and MR lookup/invalidation.
- Important symbols: `rxe_mr_init_*`, `rxe_map_mr_sg()`, `rxe_mr_copy()`, `copy_data()`, `rxe_flush_pmem_iova()`, `rxe_mr_do_atomic_op()`, `rxe_mr_do_atomic_write()`, `lookup_mr()`, `rxe_invalidate_mr()`, `rxe_reg_fast_mr()`.
- Dependencies: `ib_umem`, SG tables, page mapping, ODP stubs/helpers, PMEM detection via `region_intersects`, atomic lock `atomic_ops_lock`, and pool/refcount infrastructure.
- Integration role: this is the RXE data-plane memory translator. QP send/receive/completion paths depend on its MR access checks and copy routines.
- Risks: page-size compatibility and iova-to-page translation are subtle, especially when MR page size differs from `PAGE_SIZE`. Atomic operations require alignment and valid state. PMEM flush support depends on access flags and page classification.
- Study notes: the comments around `rxe_mr_iova_to_index()`, `rxe_set_page()`, and MR page-size cases are the key study material. This file also exposes the local/remote key security model through `lookup_mr()`.
