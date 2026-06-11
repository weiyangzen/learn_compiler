# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_branch_snapshot.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_branch_snapshot.c`
Purpose: validates branch stack snapshot capture and hit/waste accounting around `bpf_get_branch_snapshot`. Important symbols are `is_hypervisor()`, `create_perf_events()`, `kallsyms_find("bpf_testmod_loop_test", ...)`, and BSS counters `total_entries`, `test1_hits`, `wasted_entries`. Dependencies: hardware branch sampling via perf, kallsyms, and `get_branch_snapshot.skel.h`. Risks/study notes: skips on hypervisors and systems without LBR support; `address_high = address_low + 128` is explicitly heuristic.
