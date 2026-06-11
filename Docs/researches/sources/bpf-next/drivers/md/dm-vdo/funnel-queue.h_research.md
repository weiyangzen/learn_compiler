# Research: sources/bpf-next/drivers/md/dm-vdo/funnel-queue.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/funnel-queue.h`
Purpose: defines the funnel queue data structure and inlined producer-side enqueue algorithm. Important symbols: `struct funnel_queue_entry`, cacheline-aligned `struct funnel_queue`, and `vdo_funnel_queue_put()` using `xchg()` plus `WRITE_ONCE()`. Dependencies/integration: kernel atomics/cacheline macros; intended for any client embedding `funnel_queue_entry` at a stable offset. Risks/study notes: memory-ordering comments are essential here; misuse with multiple consumers or freeing/reusing entries before dequeue would violate the design assumptions.
