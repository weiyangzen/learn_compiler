# Research: sources/bpf-next/block/blk.h

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk.h`
- Internal block-layer umbrella header. It defines core helpers, prototypes, and config-dependent inline glue used across the other files in this subset.
- Relevant symbols here include queue entry helpers (`blk_try_enter_queue()`, `bio_queue_enter()`), timeout hooks (`blk_rq_timeout()`, `blk_add_timer()`), merge/split helpers (`bio_attempt_back_merge()`, `__bio_split_to_limits()`), queue freeze/debugfs helpers, request refcount helpers, and the zoned wrappers under `CONFIG_BLK_DEV_ZONED`.
- Integration role is central: `blk-throttle.c`, `blk-zoned.c`, `blk-timeout.c`, `bsg-lib.c`, `disk-events.c`, and `elevator.c` all consume APIs declared here.
- Risks/study notes: many semantics are hidden in inline helpers and compile-time stubs; for this subset, `blk_wait_io()`, `blk_zone_bio_endio()`, `blk_zone_finish_request()`, and `blk_time_get_ns()` are especially important because they bridge subsystem-specific behavior into common submission/completion flow.
