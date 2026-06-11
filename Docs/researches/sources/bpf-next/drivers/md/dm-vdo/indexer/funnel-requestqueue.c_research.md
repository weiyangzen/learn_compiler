# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/funnel-requestqueue.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/funnel-requestqueue.c`
Purpose: batching request queue for UDS/indexer work, using a main queue plus retry queue and adaptive sleep/dormancy. Important symbols: `struct uds_request_queue`, `uds_make_request_queue()`, `uds_request_queue_enqueue()`, `uds_request_queue_finish()`, worker loop `request_queue_worker()`, and batching constants (`DEFAULT_WAIT_TIME`, `MINIMUM_BATCH`, `MAXIMUM_BATCH`). Dependencies/integration: uses funnel queues, kernel wait queues/atomics, VDO thread helpers, and `struct uds_request` fields `requeued`/`unbatched`; this is a specialized request processor distinct from the generic completion work queue. Risks/study notes: ordering is only a hint, not a guarantee; wakeup logic depends on the `dormant` flag plus funnel queue memory ordering, and shutdown includes a final drain after a read barrier to catch requests queued before `running` becomes false.
