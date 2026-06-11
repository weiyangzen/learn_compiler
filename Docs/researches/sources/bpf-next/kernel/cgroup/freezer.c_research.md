# Research: sources/bpf-next/kernel/cgroup/freezer.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/freezer.c`
- Purpose: cgroup v2 freezer implementation that tracks requested freeze state, effective inherited freeze state, and actual frozen completion.
- Important symbols/configuration: `cgroup_update_frozen_flag()`, `cgroup_propagate_frozen()`, `cgroup_update_frozen()`, task hooks `cgroup_enter_frozen()` / `cgroup_leave_frozen()`, state transition helpers `cgroup_do_freeze()` and `cgroup_freeze()`, migration hook `cgroup_freezer_migrate_task()`.
- Dependencies: default-hierarchy cgroup flags/counters, `css_set_lock`, `cgroup_mutex`, task job control (`JOBCTL_TRAP_FREEZE`), signal wakeups, tracepoints in `trace/events/cgroup.h`, `ktime_get_ns()`.
- Integration role: used by cgroup core to freeze/unfreeze descendant tasks, maintain `events_file` notifications, and propagate frozen completion upward once all descendant tasks are frozen or stopped.
- Risks: correctness depends on synchronizing task state changes with cgroup counters under `css_set_lock`; empty leaf cgroups and descendant-only transitions require explicit post-iteration revisits; kernel threads are intentionally ignored.
- Study notes: distinguish `freezer.freeze`/`e_freeze` request propagation from `CGRP_FREEZE`/`CGRP_FROZEN` flags; the code tracks time spent frozen with `freeze_start_nsec` / `frozen_nsec`.
