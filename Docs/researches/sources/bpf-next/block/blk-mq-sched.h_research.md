# Research: sources/bpf-next/block/blk-mq-sched.h

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-sched.h`
- Purpose: public internal header for blk-mq scheduler operations and inline scheduler hooks.
- Important symbols: merge/dispatch declarations, `MAX_SCHED_RQ`, `blk_mq_alloc_sched_data()`, `blk_mq_sched_allow_merge()`, `blk_mq_sched_completed_request()`, `blk_mq_set_min_shallow_depth()`, `blk_mq_is_sync_read()`.
- Integration role: wraps optional elevator ops behind small inlines so core request paths can call scheduler features cheaply and conditionally.
- Semantics: `bio_mergeable()` is defined here as lack of `REQ_NOMERGE_FLAGS`; scheduler callbacks only fire when `RQF_USE_SCHED` is set.
- Risks: some helpers assume scheduler tags/elevator are present when higher-level flags say so; misuse of `RQF_USE_SCHED` would violate that contract.
- Study notes: this file is the compact map of “what the rest of block core expects from a scheduler”.
