# Research: sources/bpf-next/tools/perf/tests/perf-hooks.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/perf-hooks.c`
- Purpose: tests perf hook registration, invocation, and crash recovery.
- Important symbols: `the_hook()` mutates a caller-provided flag then triggers `SIGSEGV`; `sigsegv_handler()` calls `perf_hooks__recover()`, restores default handling, re-raises the signal, and exits if recovery fails; `test__perf_hooks()` checks the hook ran and was removed after the fault.
- Dependencies/integration: exercises `perf_hooks__set_hook()`, `perf_hooks__invoke_test()`, and `perf_hooks__get_hook()` from `perf-hooks.h`.
- Risks/study notes: signal-flow correctness is the whole point; if recovery semantics change, this test will fail or terminate the process.
