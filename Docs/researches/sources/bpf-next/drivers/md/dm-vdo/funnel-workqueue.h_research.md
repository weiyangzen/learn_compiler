# Research: sources/bpf-next/drivers/md/dm-vdo/funnel-workqueue.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/funnel-workqueue.h`
Purpose: public API for VDO work queues and queue type descriptors. Important symbols: `struct vdo_work_queue_type` with `start`/`finish` hooks and priority bounds, plus make/enqueue/finish/free/dump/query helpers. Dependencies/integration: shared by components that schedule `vdo_completion` work onto per-zone or shared worker threads. Risks/study notes: callers configure semantics indirectly through queue type and thread count; the header does not expose internals, so ownership and threading assumptions come from the implementation.
