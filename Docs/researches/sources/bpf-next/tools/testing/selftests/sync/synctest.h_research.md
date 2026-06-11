# Research: sources/bpf-next/tools/testing/selftests/sync/synctest.h

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/synctest.h`
Purpose: common declarations/macros for the sync selftests. Important symbols/config: `ASSERT` prints via `ksft_print_msg()` and returns `1`, `RUN_TEST(x)` wraps the runner, and the file declares every test entry point. Dependencies/integration: shared by all sync test `.c` files and the runner. Risks/study notes: `ASSERT` is function-return-based rather than process-aborting, so resource cleanup after a failed assertion depends on local control flow.
