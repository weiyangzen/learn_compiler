# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/cleanup.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/cleanup.c`
MTRR sanitizer/repair code that models current WB/UC coverage, searches for a more compact variable-MTRR layout, rewrites ranges, and trims RAM not covered by WB MTRRs when firmware is broken. Important pieces are `range_state[]`, `x86_get_mtrr_mem_range()`, the sanitizer search (`mtrr_calc_range_state()`, `mtrr_search_optimal_index()`), and `mtrr_trim_uncached_memory()`. It depends on E820 mutation, parsed early params (`enable_mtrr_cleanup`, `mtrr_chunk_size`, `mtrr_gran_size`, `disable_mtrr_trim`), and shared MTRR state from `generic.c`. Main risk is that this code actively changes hardware memory-type layout and visible RAM map; the heuristics are conservative but complex, so this is a prime file for studying firmware-workaround policy.
