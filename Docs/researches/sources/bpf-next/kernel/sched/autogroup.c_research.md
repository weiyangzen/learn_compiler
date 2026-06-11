# Research: sources/bpf-next/kernel/sched/autogroup.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/sched/autogroup.c`
- Purpose: implementation of scheduler autogrouping, which creates task groups derived from `root_task_group` and attaches process signal groups to them.
- Important symbols: `autogroup_init()` sets up `autogroup_default`; `autogroup_create()` allocates a new `struct autogroup` plus scheduler `task_group`; `autogroup_move_group()` retargets all threads in a signal group; `proc_sched_autogroup_set_nice()` and `proc_sched_autogroup_show_task()` provide `/proc` control/visibility.
- Configuration and dependencies: `CONFIG_SYSCTL` adds `kernel.sched_autogroup_enabled`; `CONFIG_PROC_FS` adds proc-side nice/show helpers; `CONFIG_RT_GROUP_SCHED` redirects RT scheduling entities back to the root group. Depends on scheduler group lifecycle helpers and `siglock`.
- Integration role: hooks process lifecycle via `sched_autogroup_fork()`, `sched_autogroup_exit()`, and `sched_autogroup_exit_task()`, so scheduler group selection can transparently switch from the root cgroup to per-autogroup groups.
- Risks and study notes: races with exit and cgroup movement are explicitly discussed in comments; correctness relies on reference counting and changing `signal->autogroup` while holding the task sighand lock.
