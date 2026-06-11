# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.c`
- Purpose: Generic workqueue-backed task scheduler for RXE requester/responder/completer style loops.
- Important symbols: global `rxe_wq`; `__reserve_if_idle()` manages idle/busy/armed transitions and QP ref acquisition; `do_task()` repeatedly invokes the task function up to `RXE_MAX_ITERATIONS`; `rxe_cleanup_task()`, `rxe_disable_task()`, and `rxe_enable_task()` manage drain and invalidation states; `rxe_sched_task()` queues work when appropriate.
- Dependencies/config: Uses workqueues, QP pool refs, and task state constants from `rxe_task.h`.
- Integration role: Central concurrency primitive for per-QP progress without dedicating one thread per queue pair.
- Risks/study notes: Correctness depends on exact state transitions and paired `rxe_get()/rxe_put()` around scheduled work. Draining waits via `cond_resched()` rather than explicit completions.
