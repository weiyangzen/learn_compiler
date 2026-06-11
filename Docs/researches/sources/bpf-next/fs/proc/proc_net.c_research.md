# Research: sources/bpf-next/fs/proc/proc_net.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/proc_net.c`
- Purpose: procfs support for network-namespace-specific files and `/proc/<pid>/net`.
- Important symbols/config: `seq_open_net()`, `single_open_net()`, `proc_create_net_data*()`, `proc_create_net_single*()`, `get_proc_task_net()`, per-net init/exit, `proc_net_init()`. `pde_force_lookup()` is applied to network entries.
- Dependencies/integration: bridges procfs with `struct net`, seq_file private state, per-net subsystem registration, and task nsproxy lookup. `/proc/net` is symlinked to `self/net`, while `/proc/<pid>/net` resolves through the target task’s net namespace.
- Risks/study notes: namespace lifetime handling matters: entries pin `struct net` on open and release it on close. The force-lookup flag exists because `/proc/net` content can change under namespace switching.
