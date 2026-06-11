# Research: sources/bpf-next/tools/testing/selftests/kselftest_harness.h

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_harness.h`
- Purpose: header-only mini test framework for kselftests, providing registration, fixtures, variants, assertions, skip handling, timeout handling, and a `main()` wrapper via `TEST_HARNESS_MAIN`.
- Important symbols: `TEST()/TEST_SIGNAL()`, `FIXTURE()/FIXTURE_SETUP()/FIXTURE_TEARDOWN()/FIXTURE_TEARDOWN_PARENT()`, `FIXTURE_VARIANT_ADD()`, `TEST_F*()`, `XFAIL_ADD()`, assertion/expectation macros, `SKIP()`, `TH_LOG()`, `TEST_TIMEOUT_DEFAULT`.
- Core implementation: tests/fixtures/xfails self-register with constructor priorities; fixture tests fork a child for setup+test and optionally run teardown in parent; timeout enforcement uses `pidfd_open`, `poll`, `waitpid`, and process-group `SIGKILL`.
- Dependencies/integration: depends on `kselftest.h` for KSFT result codes and reporting; shared-memory via `mmap(MAP_SHARED|MAP_ANONYMOUS)` is central to metadata/results propagation across forks.
- Risks: macro-heavy API is non-thread-safe in places (`OPTIONAL_HANDLER`/`trigger`), constructor ordering portability is explicitly shaky, and teardown semantics rely on atomic flagging plus abort-driven ASSERT behavior.
- Study notes: `__run_test()` and `__wait_for_test()` are the execution spine; `TEST_F` wrapper code explains almost all lifecycle details, including why fixture data may need `MAP_SHARED` when teardown runs in parent.
