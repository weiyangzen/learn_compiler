# Research: sources/bpf-next/drivers/md/dm-vdo/wait-queue.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/wait-queue.h`
- Purpose: declares the lightweight VDO wait-queue abstraction and its callback/matching contracts.
- Important symbols/configuration: `struct vdo_wait_queue` stores `last_waiter` and `length`; `struct vdo_waiter` stores `next_waiter` plus optional callback; inline helpers `vdo_waiter_is_waiting()`, `vdo_waitq_init()`, `vdo_waitq_has_waiters()`, and `vdo_waitq_num_waiters()`.
- Design notes in comments matter: this is a circular singly linked queue chosen to avoid unnecessary barriers, priorities, timers, and doubly linked list overhead.
- Dependencies: only compiler/types headers, keeping the abstraction cheap to include.
- Integration role: shared utility interface for VDO subsystems such as `vio_pool` that need deterministic waiter management under thread confinement.
- Risks: `next_waiter != NULL` is both membership marker and link, so double-enqueue bugs are structural corruption; the interface assumes callers manage all synchronization externally.
- Study notes: the header comments explain the mental model better than the implementation alone.
