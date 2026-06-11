# Research: sources/bpf-next/block/blk-mq-sched.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-sched.c`
- Purpose: blk-mq scheduling framework for dispatch, merge interaction, scheduler resource allocation, and scheduler debugfs wiring.
- Important symbols: `blk_mq_sched_mark_restart_hctx()`, `blk_mq_sched_dispatch_requests()`, `blk_mq_sched_bio_merge()`, `blk_mq_alloc_sched_tags()`, `blk_mq_init_sched()`, `blk_mq_exit_sched()`.
- Dispatch paths: if an elevator exists, requests come from `dispatch_request()` with budget handling and optional multi-hctx sorting; otherwise dispatch falls back to software ctx queues. `-EAGAIN` is used specifically to rerun when `hctx->dispatch` stayed non-empty and flushes might starve.
- Restart/fairness: `BLK_MQ_S_SCHED_RESTART` is synchronized with a barrier before rerunning hardware queues. `blk_mq_next_ctx()` and ctx-based dispatch round-robin across software queues.
- Scheduler resources: alloc/free helpers manage scheduler tags and scheduler-private data, including batch allocation across all queues in a shared tag set via `xarray` of `elv_change_ctx`.
- Integration role: central glue between core blk-mq dispatch, elevator ops, scheduler-owned tags, and debugfs registration.
- Risks: subtle lifetime and locking rules around `q->elevator`, shared tags, and batch scheduler switching. Dispatch loops deliberately stop on budget or driver-tag failure to avoid misleading scheduler heuristics.
- Study notes: split the file mentally into runtime dispatch/merge behavior and administrative scheduler resource management.
