# Research: sources/bpf-next/block/blk-core.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-core.c`
- Purpose: core block-layer queue and bio submission plumbing: queue lifetime, queue entry/exit, request op/error translation, BIO submission validation, plugging, polling, and I/O accounting.
- Important symbols/config: `blk_op_name[]`/`blk_op_str()`, `blk_errors[]` with `errno_to_blk_status()` and `blk_status_to_errno()`, queue ref/lifetime helpers (`blk_alloc_queue()`, `blk_put_queue()`), queue gating (`blk_queue_enter()`, `__bio_queue_enter()`), submission path (`submit_bio()`, `submit_bio_noacct()`), plug helpers (`blk_start_plug()`, `blk_finish_plug()`), `kblockd_workqueue`, `CONFIG_FAIL_MAKE_REQUEST`.
- Dependencies: request queue internals from `blk.h`, blk-mq submission/release paths, blk cgroup/throttle/ioprio helpers, PM/runtime resume helpers, zoned device checks, blk-crypto support checks, tracepoints in `trace/events/block.h`.
- Integration role: this is the front door for most block I/O. It normalizes BIOs before dispatch, enforces device/queue constraints, decides whether to route to `blk_mq_submit_bio()` or disk `fops->submit_bio()`, and records accounting/stats used by other subsystems.
- Risks: many correctness edges are here: freeze/dying queue races around `q_usage_counter`, partition remap and end-of-device validation, flush feature filtering, zoned append restrictions, atomic write size validation, and recursive submission handling via `current->bio_list`.
- Study notes: trace `submit_bio()` -> `submit_bio_noacct()` -> `submit_bio_noacct_nocheck()` -> `__submit_bio*()`; separately study queue freeze/PM interaction (`blk_try_enter_queue`, waitqueue wakeups) and plug lifecycle.
