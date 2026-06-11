# Research: sources/bpf-next/tools/perf/util/branch.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/branch.c`
- Purpose: branch sample classification/counting and presentation helpers.
- Important symbols/config: `cross_area()`, `branch_type_count()`, `branch_new_type_name()`, `branch_type_name()`, `get_branch_type()`, `branch_type_stat_display()`, `branch_type_str()`, `branch_spec_desc()`.
- Dependencies/integration: uses branch enums from `linux/perf_event.h` and stats struct from `branch.h`.
- Risks: `branch_new_type_name()` is compile-architecture-dependent (`__aarch64__`); display percentages use totals that exclude `new_counts` in `branch_type_stat_display()` but include them in `branch_type_str()`'s gating logic.
- Study notes: area crossing stats distinguish 4K and 2M boundaries using simple address masking.
