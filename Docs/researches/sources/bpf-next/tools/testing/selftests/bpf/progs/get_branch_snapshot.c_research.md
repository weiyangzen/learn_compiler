# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_branch_snapshot.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_branch_snapshot.c`
Purpose: branch-snapshot helper test that counts captured entries in a specific address range after `bpf_testmod_loop_test`. Important symbols are `entries[32]`, `address_low/high`, `test1_hits`, `wasted_entries`, `total_entries`, helper `gbs_in_range()`, and fexit program `test1()`; integration depends on perf branch snapshot support and exact address-range matching.
