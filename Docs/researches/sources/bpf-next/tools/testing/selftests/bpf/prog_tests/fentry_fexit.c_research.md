# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_fexit.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_fexit.c`
- Purpose: combined smoke test for lightweight `fentry` and `fexit` skeletons. It loads both, attaches both, test-runs one program, and then expects every `__u64` in each BSS block to be `1`.
- Dependencies/integration: uses `fentry_test.lskel.h`, `fexit_test.lskel.h`, and `bpf_prog_test_run_opts()`. Risks/study notes: relies on BSS layout being all result counters; the stray `printf()` is diagnostic noise rather than test logic.
