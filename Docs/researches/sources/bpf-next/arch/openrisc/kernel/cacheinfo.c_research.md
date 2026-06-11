# Research: sources/bpf-next/arch/openrisc/kernel/cacheinfo.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/cacheinfo.c`
- Purpose: populates Linux generic cacheinfo from OpenRISC SPR config registers.
- Important symbols: `init_cache_level()`, `populate_cache_leaves()`, helper `ci_leaf_init()`.
- Dependencies/integration: depends on `cpuinfo_or1k`, `mfspr(SPR_{D,I}CCFGR)`, generic cacheinfo APIs.
- Risks/study notes: uses `cpu_cache_is_present(SPR_UPR_DCP/ICP)` as a boolean helper even though the helper takes a mask constant; sizing logic assumes encoding formulas in SPR docs; logs directly to kernel info.
