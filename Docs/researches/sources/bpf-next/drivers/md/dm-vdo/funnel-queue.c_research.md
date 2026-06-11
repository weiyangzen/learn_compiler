# Research: sources/bpf-next/drivers/md/dm-vdo/funnel-queue.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/funnel-queue.c`
Purpose: single-consumer, multi-producer queue implementation backing several higher-level queues. Important symbols: `vdo_make_funnel_queue()`, `vdo_funnel_queue_poll()`, `vdo_is_funnel_queue_empty()`, `vdo_is_funnel_queue_idle()`, and internal `get_oldest()` stub-handling logic. Dependencies/integration: relies on the inline enqueue primitive in `funnel-queue.h`, CPU prefetch helpers, and VDO allocation; reused by work queues and request queues. Risks/study notes: the queue is only “almost” lock-free and explicitly tolerates transient states where producers have swapped `newest` but not linked `previous->next`; consumer code must tolerate `NULL` during these windows and must remain single-threaded.
