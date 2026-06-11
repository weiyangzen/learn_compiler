# Research: sources/bpf-next/tools/testing/shared/linux/lockdep.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/lockdep.h`
Purpose: minimal lockdep shim. Important symbols: `struct lock_class_key`, no-op `lockdep_set_class()`, external `lockdep_is_held`. Dependencies/integration: lets lockdep annotations compile. Risks/study notes: actual dependency tracking is absent.
