# Research: sources/bpf-next/include/linux/hung_task.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hung_task.h`
Purpose: blocker tracking support for hung-task diagnostics by encoding lock type into low bits of a lock pointer stored in `current->blocker`. Important symbols: blocker type constants/mask, `hung_task_set_blocker()`, `hung_task_clear_blocker()`, `hung_task_get_blocker_type()`, and `hung_task_blocker_to_lock()`, enabled by `CONFIG_DETECT_HUNG_TASK_BLOCKER`. Dependencies/integration: relies on scheduler `current`, `READ_ONCE/WRITE_ONCE`, and lock-pointer alignment guarantees; intended to be called by lock implementations so the hung-task detector can report what blocked a D-state task. Risks/study notes: unaligned lock pointers are silently skipped, so coverage is best-effort; misuse can overwrite an existing blocker and triggers `WARN_ON_ONCE`; this header documents the encoded ABI between lock code and diagnostics.
