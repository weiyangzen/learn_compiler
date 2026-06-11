# Research: sources/bpf-next/tools/perf/tests/openat-syscall.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/openat-syscall.c`
- Purpose: simple per-thread tracepoint count test for `sys_enter_openat`.
- Key symbols: opens the tracepoint with `evsel__open_per_thread`, performs exactly `111` `openat` calls, reads count with `evsel__read_on_cpu(evsel, 0, 0)`, and compares against `perf_counts(...)->val`.
- Dependencies/integration: minimal integration test for tracepoint creation, per-thread counting, and counter readback.
- Risks/study notes: this is the smallest baseline among the openat tests; it does not cover mmap delivery or field decoding.
