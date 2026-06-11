# Research: sources/bpf-next/block/blk-sysfs.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-sysfs.c`
- Purpose: sysfs/debugfs registration and queue attribute implementation for block queues, including blk-mq-specific attributes.
- Important symbols/configuration: attribute handlers for `nr_requests`, `async_depth`, `read_ahead_kb`, queue limits, rotational/iostats/write-cache flags, zoned settings, `rq_affinity`, polling, `io_timeout`, and optional WBT latency. Registration paths: `blk_register_queue()`, `blk_unregister_queue()`, `blk_queue_ktype`.
- Dependencies: queue limit update APIs from `blk-settings.c`, blk-mq freeze/quiesce/update APIs, elevator locking/switching, rq_qos/WBT helpers, debugfs, crypto sysfs, independent access ranges, and queue registration flags.
- Integration role: this is the user/kernel configuration surface for queue behavior. Writes often freeze or quiesce the queue, validate new limits, and then re-enable I/O. Registration also brings up blk-mq sysfs/debugfs and default scheduler state.
- Risks: locking is nontrivial. Different attributes use `limits_lock`, `elevator_lock`, `sysfs_lock`, `update_nr_hwq_lock`, or freeze/quiesce sequences. `queue_requests_store()` is especially delicate because it interacts with scheduler tag growth and elevator switching. Visibility callbacks hide unsupported zoned / timeout features dynamically.
- Study notes: map each writable attribute to its underlying state transition. Most limit writes use `queue_limits_start_update()` + `queue_limits_commit_update_frozen()`, while non-limit behavior toggles often manipulate queue flags directly.
