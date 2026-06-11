# Research: sources/bpf-next/tools/testing/selftests/sync/sync_test.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync_test.c`
Purpose: standalone kselftest runner for the sync suite. Important symbols/config: `run_test()` forks each test into a child process for isolation, `sync_api_supported()` probes `/sys/kernel/debug/sync/sw_sync`, and `ksft_set_plan(3 + 7)` declares ten tests. Dependencies/integration: ties together `kselftest.h`, `synctest.h`, fork/wait semantics, and root/debugfs availability checks. Risks/study notes: exact test plan must stay aligned with the declared `RUN_TEST()` list; failures in children do not poison later tests because of per-test process isolation.
