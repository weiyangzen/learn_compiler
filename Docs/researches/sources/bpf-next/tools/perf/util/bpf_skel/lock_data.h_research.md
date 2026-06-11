# Research: sources/bpf-next/tools/perf/util/bpf_skel/lock_data.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/lock_data.h`
- Purpose: shared struct/enum/flag definitions for lock contention BPF and userspace.
- Important symbols/config: `owner_tracing_data`, `tstamp_data`, `contention_key`, `contention_task_data`, `contention_data`, `enum lock_aggr_mode`, slab and special-lock flag definitions.
- Dependencies/integration: consumed directly by both `lock_contention.bpf.c` and `bpf_lock_contention.c`.
- Risks: bit allocations in `flags` are overloaded for lock class, slab ID, and special synthetic names.
- Study notes: `lock_addr_or_cgroup` is intentionally union-like and interpreted by aggregation mode.
