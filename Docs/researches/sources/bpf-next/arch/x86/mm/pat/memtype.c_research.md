# Research: sources/bpf-next/arch/x86/mm/pat/memtype.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/pat/memtype.c`
- Purpose: central PAT memtype manager covering PAT enablement, PAT MSR programming policy, RAM/non-RAM cache-type tracking, `/dev/mem`/pfnmap integration, and identity-map cache-attribute synchronization.
- Important symbols/config: `pat_disable()`, `pat_enabled()`, `pat_bp_init()/pat_cpu_init()`, page-flag encodings `_PGMT_*` for RAM-backed pages, `memtype_reserve()/free()`, `memtype_reserve_io()`, `memtype_kernel_map_sync()`, `reserve_pfn_range()`, `pfnmap_track()/untrack()`, and debugfs export of active memtypes.
- Dependencies/integration/risks/study notes: depends on MTRR lookup, E820/RAM walkers, the interval-tree backend in `memtype_interval.c`, `ioremap_change_attr()`, and architecture PAT tables via `update_cache_mode_entry()`. Main risk is alias correctness: conflicting cache types across mappings can corrupt data, so this file is full of conservative checks and RAM/non-RAM split handling.
