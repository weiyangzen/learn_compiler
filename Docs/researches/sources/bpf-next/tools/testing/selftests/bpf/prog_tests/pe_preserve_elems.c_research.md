# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pe_preserve_elems.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pe_preserve_elems.c`
- Purpose: verifies whether perf-event array elements survive after the userspace map FD is closed, depending on map configuration.
- Important symbols/config: `test_one_map()` opens a software perf event, stores its FD in a map, runs a BPF reader program, closes both perf event FD and then the map FD, reruns the program, and expects success only when `has_share_pe` is true.
- Dependencies/integration: uses `test_pe_preserve_elems.skel.h`, `perf_event_open`, and `bpf_prog_test_run_opts()`.
- Risks/study notes: map-lifetime semantics are encoded in the two maps `array_1` vs `array_2`; useful for studying map flags/behavior around preserving internal perf-event refs.
