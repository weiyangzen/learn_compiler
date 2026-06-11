# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_null.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_null.c`
- Purpose: tests raw tracepoint handling of NULL-like inputs and expected failure cases.
- Key symbols/config: first runs `RUN_TESTS(raw_tp_null_fail)`, then loads `raw_tp_null`, sets current TID in BSS, attaches, triggers `trigger_module_test_read(2)`, and expects invocation counter `i == 3`.
- Dependencies/integration: `raw_tp_null.skel.h`, `raw_tp_null_fail.skel.h`, test module trigger helper.
- Risks/study notes: depends on external module trigger behavior; positive-path host assertions are small, so detailed semantics live in the BPF programs.
