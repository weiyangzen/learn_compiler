# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mw.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mw.c`
- Purpose: RXE memory-window support for type 1 and type 2 MWs, including bind and invalidate flows.
- Important symbols: `rxe_alloc_mw()/rxe_dealloc_mw()`, `rxe_bind_mw()`, `rxe_invalidate_mw()`, `rxe_lookup_mw()`, and the validation helpers `rxe_check_bind_mw()` / `rxe_check_invalidate_mw()`.
- Dependencies: MW and MR pools, PD/QP ownership, MR bind access flags, and per-MW spinlock serialization.
- Integration role: extends MR access control with temporary windowed remote access, matching verbs semantics.
- Risks: type-1 vs type-2 rules differ materially. Bind correctness depends on PD match, MR bind permission, address-range checks, and MW state. Type-2 MWs also pin the owning QP until invalidated/cleaned up.
- Study notes: the validation comments cite specific spec rules (`C10-*`, `o10-*`), making this a good focused file for verbs semantic study.
