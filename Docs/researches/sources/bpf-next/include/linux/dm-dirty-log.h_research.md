# Research: sources/bpf-next/include/linux/dm-dirty-log.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-dirty-log.h`
Purpose: pluggable dirty-region log interface for device-mapper mirror/replication logic. It defines both the runtime log object and the registration API for log implementations.

Important symbols: `region_t`, `struct dm_dirty_log`, `struct dm_dirty_log_type`, the rich method table (`ctr`, suspend/resume hooks, region state predicates, flush, mark/clear, recovery helpers, status, remote recovery check), and registration/creation APIs. Dependencies are `struct dm_target`, device-mapper core types, module ownership, and list management.

Integration role: mirror-like targets instantiate a named dirty-log backend and use it to track dirty, in-sync, and recovering regions. Risks center on blocking behavior and contract precision: many callbacks may sleep, `in_sync()` has a four-way return contract including `-EWOULDBLOCK`, and recovery-related callbacks are split between assignment and status reporting.

Study notes: the header is the subsystem’s plugin contract; the distinction between `in_sync()` and `get_resync_work()` is especially important.
