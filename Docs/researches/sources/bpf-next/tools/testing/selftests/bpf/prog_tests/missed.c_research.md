# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/missed.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/missed.c`
- Purpose: validates “missed”/recursion accounting for kprobes, kprobe.multi, and tracepoint programs when nested execution is suppressed.
- Important symbols/config: `test_missed_perf_kprobe()` reads `bpf_link_info.perf_event.kprobe.missed`; `get_missed_count()` reads `bpf_prog_info.recursion_misses`; other tests trigger a program and assert specific miss counts on attached probes.
- Dependencies/integration: uses three skeletons for different recursion scenarios and `bpf_prog_test_run_opts()` to trigger the paths.
- Risks/study notes: excellent study file for the distinction between perf-event kprobe “missed” counts and generic `recursion_misses` in prog info.
