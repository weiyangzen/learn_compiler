# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map_raw_tp.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map_raw_tp.c`
- Purpose: validates the raw-tracepoint variant of stacktrace map collection using a prebuilt object file instead of a generated skeleton.
- Important symbols: loads `./stacktrace_map.bpf.o` as `BPF_PROG_TYPE_RAW_TRACEPOINT`, attaches `oncpu` to `sched_switch`, then performs the same stackid/stackmap key correspondence checks.
- Dependencies: raw libbpf object APIs, `bpf_find_map()`, and the external ELF `stacktrace_map.bpf.o`.
- Integration role: complements skeleton-based tests by exercising the older object-file path and raw tracepoint attach flow.
- Risks/study notes: no stack-IP content comparison here, only map-set consistency; external object filename is hardcoded.
