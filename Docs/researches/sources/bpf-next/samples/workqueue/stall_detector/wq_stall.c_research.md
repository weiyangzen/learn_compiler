# Research: sources/bpf-next/samples/workqueue/stall_detector/wq_stall.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/workqueue/stall_detector/wq_stall.c`
- Purpose: deliberate repro module for workqueue stall detection by making a worker sleep after clearing `PF_WQ_WORKER`, leaving queued work stranded.
- Important symbols: `stall_work1_fn()` queues `stall_work2`, clears `current->flags &~= PF_WQ_WORKER`, then blocks in `wait_event_idle()`; `stall_work2_fn()` logs when/if it eventually runs; module exit wakes the waiter and flushes both works.
- Dependencies/integration: built on core workqueue APIs, wait queues, atomics, and scheduler flags. The comments explain the exact interaction with `pool->nr_running`, `need_more_worker()`, and watchdog firing.
- Risks/study notes: this intentionally corrupts normal workqueue invariants and should only be used for detector testing. The sample is especially useful for understanding why `PF_WQ_WORKER` bookkeeping matters to concurrency management.
