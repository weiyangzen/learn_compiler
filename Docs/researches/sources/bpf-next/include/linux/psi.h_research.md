# Research: sources/bpf-next/include/linux/psi.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psi.h`
Purpose: public entry points for PSI (pressure stall information) accounting, display, polling triggers, and cgroup integration. Important symbols are `psi_disabled`, `psi_system`, `psi_memstall_enter/leave`, `psi_show`, trigger creation/destruction/polling, and cgroup helpers like `psi_cgroup_alloc()` and `cgroup_move_task()` behind `CONFIG_PSI`. Integration crosses scheduler, cgroups, kernfs polling, and seq_file; risk is that disabled builds collapse to stubs, including `cgroup_move_task()` becoming only an RCU pointer assignment.
