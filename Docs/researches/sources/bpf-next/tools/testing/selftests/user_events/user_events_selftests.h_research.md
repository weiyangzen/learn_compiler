# Research: sources/bpf-next/tools/testing/selftests/user_events/user_events_selftests.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/user_events_selftests.h`
Purpose: shared setup helpers for user-events tests. Important symbols: `tracefs_enabled()`, `user_events_enabled()`, `tracefs_unmount()`, and fixture macros `USER_EVENT_FIXTURE_SETUP` / `USER_EVENT_FIXTURE_TEARDOWN`. Integration role: centralizes root checks, tracefs auto-mounting, and skip-vs-fail policy for the whole user_events suite. Risks/study notes: setup may mount `/sys/kernel/tracing` and teardown conditionally unmounts it, so tests affect global system state.
