# Research: sources/bpf-next/arch/arm64/kernel/cacheinfo.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/cacheinfo.c`
Purpose: cache topology detection and cacheinfo population for arm64.

Important symbols/configuration: `cache_line_size()`, `get_cache_type()`, `detect_cache_level()`, `early_cache_level()`, `init_cache_level()`, `populate_cache_leaves()`.

Dependencies/integration: uses `CLIDR_EL1`, ACPI or DT cache-level info, `cpu_cacheinfo`, and generic cacheinfo framework.

Risks/study notes: firmware may report external unified caches absent from CLIDR, so leaf counts can be extended beyond architected levels. Population assumes separate I/D caches need two leaves.
