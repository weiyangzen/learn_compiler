# Research: sources/bpf-next/tools/testing/selftests/sched_ext/test_example.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/test_example.c`
Purpose: selftest-of-the-test-framework, validating `setup`/`run`/`cleanup` callback order and context passing. Important symbols: static booleans for callback phases, shared `context`, and `REGISTER_SCX_TEST(&example)`. Integration: runs under the same `runner` as real tests, so it checks framework plumbing in situ. Study note: `cleanup()` uses `SCX_BUG_ON` rather than returning a failure code, so framework contract violations are fatal.
