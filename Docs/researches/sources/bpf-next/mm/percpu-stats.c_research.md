# Research: sources/bpf-next/mm/percpu-stats.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/percpu-stats.c`
- **Purpose:** Debugfs reporting for percpu allocator global and per-chunk statistics.
- **Important symbols/config:** `percpu_stats_show()` emits allocator geometry (`pcpu_stats_ai`), global lifetime/current counters (`pcpu_stats`), and per-chunk fragmentation stats; `chunk_map_stats()` derives allocation/free fragment sizes from `alloc_map` and `bound_map`, then reports fragmentation and current allocation size distribution.
- **Dependencies:** Uses debugfs/seq_file, percpu internal state (`pcpu_chunk_lists`, slots, reserved/first chunk markers), `sort()`, and `vmalloc` for a temporary analysis buffer.
- **Integration role:** Pure observability layer for the percpu allocator, useful when investigating fragmentation or chunk churn.
- **Risks:** The maximum allocation-count estimate can race with concurrent allocator activity, so the code explicitly retries with a larger buffer if needed; stats are debug-oriented snapshots, not stable transactionally consistent data.
- **Study notes:** Free fragments are encoded as negative sizes before sorting so the largest free extents naturally cluster first. The output distinguishes reserved, first, sidelined, and to-depopulate chunks.
