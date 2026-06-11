# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map_skip.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map_skip.c`
- Purpose: tests stacktrace collection with frame skipping and reduced expected depth.
- Important symbols: `TEST_STACK_DEPTH` is fixed at 2; BSS fields `pid`, `control`, and `failed` coordinate target selection, stop flag, and BPF-side validation outcome.
- Dependencies: `stacktrace_map_skip.skel.h` and shared map comparison helpers.
- Integration role: same collection pattern as `stacktrace_map.c`, but validates a truncated stack against `stack_amap`.
- Risks/study notes: assumes a stable two-frame expectation from the paired BPF program; still uses sleep-based triggering.
