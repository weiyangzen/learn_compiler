# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.h`
- Purpose: Core RXE type definitions shared across the implementation.
- Important symbols: Inline helpers like `pkey_match()`, `psn_compare()`, `rkey_is_mw()`, object structs for `rxe_dev`, `rxe_qp`, `rxe_mr`, `rxe_cq`, `rxe_srq`, responder resource structs, access-mask enums, and conversion helpers `to_r*()`.
- Dependencies/config: Pulls in pool/task/counter headers and RDMA core types. Many fields are protocol-state storage referenced across requester/responder/completer code.
- Integration role: This is the internal ABI of the RXE driver.
- Risks/study notes: Several structs embed synchronization-sensitive state directly (`state_lock`, timers, queues, refs). `psn_compare()` uses signed wraparound arithmetic by left-shifting the difference, so readers should understand the PSN comparison convention before modifying it.
