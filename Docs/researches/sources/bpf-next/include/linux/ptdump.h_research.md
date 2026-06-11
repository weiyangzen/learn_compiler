# Research: sources/bpf-next/include/linux/ptdump.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptdump.h`
Purpose: page-table dumping/checking interface. Key symbols are `struct ptdump_range`, `struct ptdump_state` with per-level callbacks/effective-protection hooks, `ptdump_walk_pgd_level_core()`, `ptdump_walk_pgd()`, `ptdump_check_wx()`, and `debug_checkwx()`. Integration is MM/debug tooling; risk is arch/MM-type dependence and optional `CONFIG_DEBUG_WX` enforcement.
