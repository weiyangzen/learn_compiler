# Research: sources/bpf-next/tools/tracing/rtla/tests/unit/unit_tests.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/tests/unit/unit_tests.c`
- Purpose: Check-based unit tests for core `utils` parsing helpers.
- Important symbols/config: tests cover `strtoi()`, `parse_cpu_set()`, and `parse_prio()`; `nr_cpus` is defined in-test and set to `8` so `parse_cpu_set()` can validate bounds without full rtla runtime.
- Dependencies/integration: links directly against `../../src/utils.h` and expects corresponding implementation at build time; uses `check.h` test macros and runner API.
- Risks/study notes: coverage is narrow relative to `utils.c`; tests do not exercise cgroup, DMA latency, deadline-unit error branches beyond one `d:10ms:100ms` happy path and one invalid period ordering.
