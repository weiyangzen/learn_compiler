# Research: sources/bpf-next/include/trace/events/oom.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/oom.h`
Purpose: traces OOM-scoring changes, reclaim retry state, victim marking, reaper activity, and compaction retry decisions. Important symbols/configuration: `PG_COUNT_TO_KB()` normalizes page counts, `reclaim_retry_zone` prints zone indices via `ZONE_TYPE`, `mark_victim` snapshots multiple `mm` counters, and `compact_retry` exists only under `CONFIG_COMPACTION`. Dependencies: `linux/tracepoint.h`, `trace/events/mmflags.h`, memory-management helpers like `get_mm_counter()`, `mm_pgtables_bytes()`, and zonelist accessors. Integration role: central observability for OOM killer and reclaim decision paths. Risks/study notes: callers must provide valid `task->mm`/`task->signal` context, units are mixed but mostly converted to kB, and compact-result translation (`compact_result_to_feedback`) is part of the visible semantics.
