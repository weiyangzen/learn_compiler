# Research: sources/bpf-next/include/linux/migrate_mode.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/migrate_mode.h`
Purpose: small enum header separating migration modes and migration reasons from the larger migration API.

Important symbols:
- `enum migrate_mode`: `MIGRATE_ASYNC`, `MIGRATE_SYNC_LIGHT`, `MIGRATE_SYNC`.
- `enum migrate_reason`: classification for compaction, memory failure, hotplug, syscall/cpuset, mbind, NUMA balancing, demotion, DAMON, etc.

Dependencies/integration: included by migration code and headers such as `migrate.h`; `MR_TYPES` also sizes the `migrate_reason_names` array there.

Risks: reason ordering is ABI-like inside the kernel for stats/debug arrays. New reasons must keep `MR_TYPES` last.

Study notes: useful to read first before `migrate.h`, since it clarifies the semantic difference between migration “mode” and “reason”.
