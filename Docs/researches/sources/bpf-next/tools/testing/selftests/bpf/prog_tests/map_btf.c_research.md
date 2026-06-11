# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_btf.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_btf.c`
- Purpose: regression tests around map-BTF lifetime and deferred free ordering for ordinary maps and map-in-map cases.
- Important symbols/config: `do_test_normal_map_btf()` duplicates an array map FD, creates many percpu arrays to slow deferred frees, syncs RCU, then drops references; `do_test_map_in_map_btf()` duplicates `inner_array`, deletes it from `outer_array`, waits, then closes the final FD.
- Dependencies/integration: depends on `normal_map_btf.skel.h`, `map_in_map_btf.skel.h`, `kern_sync_rcu()`, and duplicate map FDs to control lifetime.
- Risks/study notes: timing-based (`usleep`) and lifetime-sensitive; study as a map/BTF reference-count test rather than functional map access test.
