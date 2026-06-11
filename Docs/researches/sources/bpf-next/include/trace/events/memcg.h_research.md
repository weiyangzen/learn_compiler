# Research: sources/bpf-next/include/trace/events/memcg.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/memcg.h`
- Purpose: traces memcg rstat state/event modifications and flush decisions.
- Important symbols: event classes `memcg_rstat_stats` and `memcg_rstat_events`, plus `memcg_flush_stats`; all key by `cgroup_id(memcg->css.cgroup)`.
- Dependencies/integration: depends on `struct mem_cgroup` and memcontrol/rstat infrastructure. Risk/study note: the `item` field is numeric here; interpretation requires the matching enum/constants from memcg code.
