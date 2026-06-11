# Research: sources/bpf-next/tools/testing/selftests/sync/sync_wait.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync_wait.c`
Purpose: validates merged-fence waiting across multiple independent timelines. Important symbols/config: `test_fence_multi_timeline_wait()` creates three fences, merges them, checks active/signaled counts after each timeline advance, and finally does a successful blocking wait. Dependencies/integration: depends on sync merge/count/wait helpers and sw_sync timeline incrementing. Risks/study notes: this is the clearest cross-timeline semantic check in the suite because it verifies incremental partial signaling state.
