# Research: sources/bpf-next/tools/testing/selftests/sched_ext/runner.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/runner.c`
Purpose: serial test runner for all sched_ext selftests, with constructor-based registration and KTAP-like `ok/not ok` output per test. Important symbols: global registry `__scx_tests`, `scx_test_register()`, `run_test()`, filter/list/quiet flags, and summary of passed/skipped/failed tests. Dependencies/integration: linked with every testcase object; serial execution is required because only one host-wide sched_ext scheduler can be loaded at a time. Risks/study notes: `cleanup()` is skipped if `setup()` fails or skips by design; output buffering is explicitly flushed before tests to avoid duplicated preambles after `fork()`.
