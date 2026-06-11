# Research: sources/bpf-next/kernel/sched/autogroup.h

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/sched/autogroup.h`
- Purpose: public scheduler-internal interface for autogroup support, with config-gated real definitions vs. no-op stubs.
- Important symbols: `struct autogroup` carries `kref`, `task_group *tg`, lock, id, and nice value; `autogroup_task_group()` is the main inline selector that redirects a task to `p->signal->autogroup->tg` when enabled.
- Configuration and dependencies: everything is under `CONFIG_SCHED_AUTOGROUP`; otherwise callers get inert inline stubs. Depends on scheduler internals via `"sched.h"`.
- Integration role: provides the decision point used by scheduler code to substitute autogroup task groups without forcing callers to understand the implementation.
- Study notes: `sysctl_sched_autogroup_enabled` is read locklessly with `READ_ONCE()`, so runtime enable/disable is expected.
