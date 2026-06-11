# Research: sources/bpf-next/tools/perf/tests/builtin-test.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/builtin-test.c`
- Purpose: main `perf test` command implementation and harness, including suite registration, filtering, parallel/sequential execution, skip handling, workloads, and leak checks.
- Important symbols/config: `generic_tests`, `arch_tests`, `workloads`, `start_test()` / `finish_test()`, `build_suites()`, and CLI flags like `--skip`, `--dont-fork`, `--sequential`, `--runs-per-test`, `--workload`, and `--objdump`.
- Dependencies/integration: integrates nearly all perf unit/script tests, `run-command` child management, `/proc/self/fd` leak detection, and signal trapping around forked children.
- Risks/study notes: control flow is complex because it mixes child stderr polling, signal-based aborts, exclusive-test scheduling, and dynamic script-suite discovery; this file is the key entry point for understanding how standalone tests are surfaced to users.
