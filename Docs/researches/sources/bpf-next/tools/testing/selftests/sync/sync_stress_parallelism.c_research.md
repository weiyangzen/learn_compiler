# Research: sources/bpf-next/tools/testing/selftests/sync/sync_stress_parallelism.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/sync_stress_parallelism.c`
Purpose: two-thread stress test using a single shared timeline as a sequencing primitive. Important symbols/config: `test_data_two_threads`, per-thread fence value `i * 2 + thread_id`, and shared `counter` assertions after blocking waits. Dependencies/integration: pthread-based concurrency atop sw_sync; executed by the sync test runner. Risks/study notes: this is effectively a happens-before test around shared memory visibility and synchronization ordering, but it assumes the sync framework provides enough ordering for the shared counter accesses.
