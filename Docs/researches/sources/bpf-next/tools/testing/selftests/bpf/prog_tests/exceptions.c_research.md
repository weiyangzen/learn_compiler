# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exceptions.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exceptions.c`
- Purpose: comprehensive exception-handling test harness. It runs a large success matrix via `bpf_prog_test_run_opts()`, a failure suite via `RUN_TESTS(exceptions_fail)`, assertion-focused tests via `RUN_TESTS(exceptions_assert)`, and many extension/fentry/fexit/fmod_ret compatibility checks through the `RUN_EXT` macro.
- Dependencies/integration: uses four skeletons (`exceptions`, `exceptions_ext`, `exceptions_fail`, `exceptions_assert`), a jump table map, packet fixtures, and attach-target rewriting for extension/tracing programs. Risks/study notes: this is a policy-rich harness encoding which combinations may target exception callbacks or subprogs; verifier log substring checks are important for understanding intended rejection modes.
