# Research: sources/bpf-next/drivers/md/bcache/writeback.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/writeback.h`
- Purpose: Constants, structs, inline helpers, and exported prototypes for bcache writeback.
- Important symbols/configuration: Cutoff thresholds (`CUTOFF_WRITEBACK*`), rate update timing constants, auto-GC and fragmentation thresholds, and dirty-init thread cap define policy limits. `struct bch_dirty_init_state` coordinates parallel dirty scanning. `should_writeback()` encodes the high-level decision gate for caching writes in writeback mode.
- Dependencies/integration: Inlines depend on `struct cached_dev`, `struct bcache_device`, and cache-set GC stats. `bch_writeback_add()` bridges fast-path dirtying to persistent state change and thread wakeup.
- Risks: `should_writeback()` mixes mode, detach, congestion, request flags, and partial-stripe policy in one inline, so behavior changes here are system-wide. `offset_to_stripe()` logs and fails on out-of-range offsets, making stripe-size correctness important for all callers.
- Study notes: This header is the compact policy summary for writeback mode. Read it before the implementation if the goal is understanding decision conditions rather than mechanics.
