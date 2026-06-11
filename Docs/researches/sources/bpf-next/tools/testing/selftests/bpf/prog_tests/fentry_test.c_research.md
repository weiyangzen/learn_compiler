# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_test.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_test.c`
- Purpose: tests normal fentry attach/detach/re-attach behavior and a separate many-args scenario. `fentry_test_common()` attaches, verifies double-attach fails, test-runs, checks all BSS counters, detaches, zeros BSS, and repeats.
- Dependencies/integration: uses `fentry_test.lskel.h`, `fentry_many_args.skel.h`, and `trigger_module_test_read(1)` for the many-args case. Risks/study notes: good example of using generated lightweight-skeleton attach helpers like `__test1__attach()`.
