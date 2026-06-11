# Research: sources/bpf-next/tools/testing/selftests/sync/sync_alloc.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync_alloc.c`
Purpose: basic allocation sanity tests for timelines and fences. Important symbols/config: `test_alloc_timeline()`, `test_alloc_fence()`, `test_alloc_fence_negative()`; uses `ASSERT` for immediate failure. Dependencies/integration: exercises `sw_sync_timeline_create()`, `sw_sync_fence_create()`, and the validity/destroy helpers from the support layer. Risks/study notes: negative-path coverage is minimal and only checks invalid FD handling for fence creation.
