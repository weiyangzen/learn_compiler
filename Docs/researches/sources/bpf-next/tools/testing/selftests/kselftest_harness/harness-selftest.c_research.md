# Research: sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.c`
- Purpose: self-test binary that exercises the harness API and edge cases: pass/fail assertions, signal-expected tests, fixture setup/teardown, timeout, setup failure, raw `exit()` result codes, and misuse of low-level ksft result APIs.
- Important symbols: `test_helper()`, standalone `TEST()` cases, `FIXTURE(fixture)` and `FIXTURE(fixture_parent)`, `TEST_F_TIMEOUT`, and the custom `main()` that disables coredumps.
- Dependencies/integration: includes `kselftest_harness.h`; overrides `TH_LOG_STREAM` to `stdout` so output matches the golden file deterministically.
- Risks: several tests intentionally abort/fail/timeout, so output ordering and process behavior are part of the contract; direct calls like `standalone_pass(_metadata)` and `fixture_pass(...)` also validate internal composability assumptions.
- Study notes: this file is effectively executable documentation for harness semantics, especially setup failure and parent-process teardown behavior.
