# Research: sources/bpf-next/tools/perf/util/branch.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/branch.h`
- Purpose: branch sample data structures and inline helpers.
- Important symbols/config: `struct branch_flags` bitfield layout, `branch_info`, `branch_entry`, `branch_stack`, `perf_sample__branch_entries()`, `branch_type_stat`.
- Dependencies/integration: consumed by branch analysis code and perf sample parsing.
- Risks: bitfield layout depends on perf ABI; `perf_sample__branch_entries()` trusts `sample->no_hw_idx` to interpret variable wire format correctly.
- Study notes: `branch_to` exists in stats but is not touched in the visible `.c` file.
