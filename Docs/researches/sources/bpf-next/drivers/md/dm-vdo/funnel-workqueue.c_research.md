# Research: sources/bpf-next/drivers/md/dm-vdo/funnel-workqueue.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/funnel-workqueue.c`
Purpose: builds worker-thread execution queues on top of funnel queues, with optional round-robin fanout across multiple service threads. Important symbols: `struct vdo_work_queue`, `simple_work_queue`, `round_robin_work_queue`, `vdo_make_work_queue()`, `vdo_enqueue_work_queue()`, `wait_for_next_completion()`, `service_work_queue()`, `vdo_dump_*()`. Dependencies/integration: depends on funnel queues, VDO completions, kernel kthreads/waitqueues/per-cpu rotor, and queue-type hooks; this is the general async execution substrate for VDO completions. Risks/study notes: priority handling is best-effort, not strict; wakeup suppression hinges on `idle` and memory barriers; shutdown assumes no further enqueueing after `vdo_finish_work_queue()`.
