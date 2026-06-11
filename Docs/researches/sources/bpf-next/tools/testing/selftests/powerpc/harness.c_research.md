# Research: sources/bpf-next/tools/testing/selftests/powerpc/harness.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/harness.c`
Purpose: common fork-based harness for running each test in its own process group with timeout handling and Subunit-style reporting. Important symbols are `timeout`, `run_test()`, `test_harness_set_timeout()`, and `test_harness()` which maps `MAGIC_SKIP_RETURN_VALUE` to a skip result. Integration is broad across the powerpc tree; study notes are its SIGALRM/SIGINT-based kill-escalation model and deliberate post-wait `kill(-pid, SIGTERM)` cleanup of lingering helper threads/processes.
