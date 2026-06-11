# Research: sources/bpf-next/block/blk-flush.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-flush.c`
- Purpose: state machine for sequencing `REQ_PREFLUSH` and `REQ_FUA` around data writes when device cache semantics require preflush and/or postflush operations.
- Important symbols/config: sequence bits `REQ_FSEQ_*`, pending timeout `FLUSH_PENDING_TIMEOUT`, state helpers (`blk_flush_cur_seq()`, `blk_flush_complete_seq()`), flush request endio `flush_end_io()`, scheduler `blk_kick_flush()`, data completion `mq_flush_data_end_io()`, entrypoint `blk_insert_flush()`, userspace helper `blkdev_issue_flush()`.
- Dependencies: blk-mq queueing/requeueing/tag handling, queue write-cache and FUA capability flags, per-hctx `blk_flush_queue`, request completion path semantics.
- Integration role: intercepts flush/FUA-marked requests and either short-circuits, passes them through directly, or turns them into multi-step preflush/data/postflush execution while preserving original request completion behavior.
- Risks: sequencing is subtle: some requests complete twice internally, tags are borrowed/reused for synthetic flush requests, and pending/running indices plus `flush_data_in_flight` gates determine when flushes can issue.
- Study notes: start with the policy table in `blk_insert_flush()`: no-op, direct data, data+postflush, or full state machine. Then trace how `flush_end_io()` advances every waiting request to its next stage.
