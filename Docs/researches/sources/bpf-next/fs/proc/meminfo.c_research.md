# Research: sources/bpf-next/fs/proc/meminfo.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/meminfo.c`
- Purpose: implements `/proc/meminfo` by aggregating systemwide MM and VM statistics.
- Important symbols/config: `show_val_kb()`, `meminfo_proc_show()`, weak `arch_report_meminfo()`, `proc_meminfo_init()`. Many `#ifdef`s gate extra fields: `CONFIG_HIGHMEM`, `CONFIG_ZSWAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_CMA`, `CONFIG_UNACCEPTED_MEMORY`, `CONFIG_MEMORY_FAILURE`.
- Dependencies/integration: depends on `si_meminfo`, `si_swapinfo`, vmstat counters, hugetlb reporting, zswap, CMA, and architecture hook output.
- Risks/study notes: mostly formatting and counter selection. Several values are synthesized from multiple counters (`Cached`, `KReclaimable`, slab totals), so consumers should treat the file as a point-in-time summary, not a transactionally consistent snapshot.
