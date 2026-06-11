# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.h`
- Purpose: Task-state definitions and scheduler API.
- Important symbols: `TASK_STATE_*`, `struct rxe_task`, and lifecycle/scheduling functions.
- Dependencies/config: `struct rxe_task` embeds a `work_struct`, spinlock, backpointer to `struct rxe_qp`, counters, and callback.
- Integration role: Shared by QP send/receive task machinery and any RXE code needing the short-loop workqueue pattern.
- Risks/study notes: Minimal header; semantics are in `rxe_task.c`.
