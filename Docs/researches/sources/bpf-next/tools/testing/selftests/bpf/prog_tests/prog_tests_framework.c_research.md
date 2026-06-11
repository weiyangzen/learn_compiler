# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_tests_framework.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_tests_framework.c`
- Purpose: self-test for the selftest framework itself: subtest bookkeeping and expected-message matching.
- Key symbols/config: `clear_test_state()`, `test_prog_tests_framework()` checks `skip_cnt/error_cnt/subtest_num`; `test_prog_tests_framework_expected_msgs()` feeds `validate_msgs()` with positive and negative substring patterns.
- Dependencies/integration: global `env.test_state`/`env.subtest_state`, `testing_helpers.h`, and the framework’s logging buffer behavior.
- Risks/study notes: useful for understanding harness semantics, especially how skipped/failed subtests affect counters and how negative expected-message patterns are represented.
