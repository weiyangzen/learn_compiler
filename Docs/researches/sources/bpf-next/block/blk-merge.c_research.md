# Research: sources/bpf-next/block/blk-merge.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-merge.c`
- Purpose: block-layer bio splitting and request/bio merge logic, enforcing queue limits, segment rules, cgroup/integrity/crypto compatibility, and scheduler interactions.
- Important symbols: `bio_split_io_at()`, `bio_submit_split_bioset()`, `bio_split_rw()`, `bio_split_write_zeroes()`, `ll_back_merge_fn()`, `blk_attempt_bio_merge()`, `blk_mq_sched_try_merge()`.
- Splitting: computes legal split points from queue limits such as max sectors, segment count, virtual boundary gaps, logical/physical block alignment, discard granularity, zone append rules, and atomic write constraints. `REQ_NOWAIT` bios fail with `-EAGAIN` instead of being split.
- Merging: back/front/discard merges require operation, cgroup, integrity, crypto, write-hint/stream, ioprio, and atomic-write compatibility. Mixed failfast attributes are normalized via `blk_rq_set_mixed_merge()`.
- Accounting/integration: updates segment counts, request length, stats, tracepoints, rq-qos merge hooks, scheduler merge callbacks, and zone-write-plugging behavior.
- Risks: very subtle invariants around virtual gaps, bvec splitting, zone append non-splittability, and polled I/O (`bio_clear_polled()` when splitting). A bad limit combination can make a bio unsplittable and fail with `-EINVAL`.
- Study notes: separate the file into two concerns: “how a bio is cut to fit hardware” and “when existing requests/bios can be coalesced without violating semantics”.
