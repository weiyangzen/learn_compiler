# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.h`
- Purpose: Pool API and common embedded element definitions.
- Important symbols: `enum rxe_elem_type`, `struct rxe_pool_elem`, `struct rxe_pool`, and helper macros `rxe_add_to_pool()`, `rxe_get()`, `rxe_put()`, `rxe_cleanup()`, `rxe_finalize()`.
- Dependencies/config: Designed for embedding `struct rxe_pool_elem` inside every managed object type.
- Integration role: Provides the reference-counting and indexed-lookup API used across verbs, responder, QP, and MR code.
- Risks/study notes: Callers must honor the add/finalize split and only expose objects after successful initialization.
