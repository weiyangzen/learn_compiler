# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.h`
- Purpose: Inline circular-buffer implementation and ownership rules for driver/client/ULP shared queues.
- Important symbols: `enum queue_type`, `struct rxe_queue`, index helpers (`queue_next_index`, `queue_*_addr`), state helpers (`queue_empty`, `queue_full`, `queue_count`), and producer/consumer advance functions with acquire/release semantics.
- Dependencies/config: Assumes `struct rxe_queue_buf` layout from elsewhere and relies on memory ordering primitives for shared access.
- Integration role: Used everywhere ring buffers appear: SQ, RQ, SRQ, and CQ.
- Risks/study notes: Queue semantics depend on which side owns which index for each `queue_type`; misuse triggers warnings and can corrupt shared state. Capacity is always `slots - 1`.
