# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/nested_trust.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/nested_trust.c`
- Purpose: dispatches nested-trust verifier/runtime suites, plus nested-acquire tests when `testmod` is available.
- Important symbols/config: `RUN_TESTS(nested_trust_success)`, `RUN_TESTS(nested_trust_failure)`, conditional `RUN_TESTS(nested_acquire)`.
- Dependencies/integration: entirely skeleton-driven apart from the `env.has_testmod` gate.
- Risks/study notes: no host logic beyond suite composition.
