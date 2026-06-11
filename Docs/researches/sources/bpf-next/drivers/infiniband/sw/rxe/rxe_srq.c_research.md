# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_srq.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_srq.c`
- Purpose: Shared receive queue validation, creation, resize/limit modification, and cleanup.
- Important symbols: `rxe_srq_chk_init()`/`rxe_srq_chk_attr()` validate limits; `rxe_srq_from_init()` allocates the queue and userspace mmap info; `rxe_srq_from_attr()` performs resize via `rxe_queue_resize()`; `rxe_srq_cleanup()` releases PD and queue.
- Dependencies/config: Builds on queue infrastructure and SRQ-related structures in `rxe_verbs.h`.
- Integration role: Provides the shared-RQ variant consumed by responder code when a QP is attached to an SRQ.
- Risks/study notes: SRQ limit events are consumed by responder-side dequeue logic, not here. Resize response handling comments indicate an awkward UAPI shape.
