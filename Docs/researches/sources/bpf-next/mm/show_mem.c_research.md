# Research: sources/bpf-next/mm/show_mem.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/show_mem.c`
- Purpose: generic MM diagnostics for memory summaries, including `si_mem_available()`, `si_meminfo()`, per-node variants, and the detailed `__show_mem()` dump.
- Important symbols: `_totalram_pages`, `totalreserve_pages`, `totalcma_pages`, `si_mem_available()`, `show_free_areas()`, and `__show_mem()`.
- Dependencies and integration: consumes vmstat/node/zone state, cpuset filtering, hugetlb reporting, swap-cache reporting, and optional allocation profiling. Output is built from global and per-node page-state counters rather than walking objects directly.
- Risks: `si_mem_available()` is an estimate, not a hard guarantee; it intentionally discounts only part of page cache and reclaimable slab. Diagnostic output is mostly lockless snapshotting, so values can be transient or internally inconsistent under heavy churn.
- Study notes: `show_mem_node_skip()` explains cpuset-aware filtering. `show_free_areas()` is the core printer: first global totals, then per-node totals, then per-zone watermarks/free lists, then hugetlb and swap-cache summaries.
