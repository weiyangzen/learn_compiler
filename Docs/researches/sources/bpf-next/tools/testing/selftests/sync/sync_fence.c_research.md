# Research: sources/bpf-next/tools/testing/selftests/sync/sync_fence.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync_fence.c`
Purpose: one-timeline behavior tests for waiting and merge semantics. Important symbols/config: `test_fence_one_timeline_wait()` verifies timeout-before-signal and success-after-increment; `test_fence_one_timeline_merge()` builds merged fence `d` from `a/b/c`. Dependencies/integration: relies on `sync_wait()`, `sync_merge()`, and status counting helpers. Risks/study notes: the merge test appears to copy-paste `sync_fence_count_with_status(a, ...)` into assertions meant for `b/c/d`, so its coverage is weaker than the messages imply.
