# Research: sources/bpf-next/tools/sched_ext/scx_userland.bpf.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_userland.bpf.c`
- Purpose: sched_ext BPF half of a hybrid scheduler where some tasks stay kernel-scheduled and others are handed to a user-space scheduler.
- Important symbols: queue maps `enqueued` and `dispatched`, `task_ctx_stor`, counters `nr_failed_enqueues` / `nr_kernel_enqueues` / `nr_user_enqueues`, coordination flags `nr_queued`, `nr_scheduled`, `usersched_needed`, `usersched_pid`, `num_possible_cpus`.
- Dependencies: `scx/common.bpf.h`, shared task payload struct from `scx_userland.h`, sched_ext helpers for task lookup, DSQ insert, idle CPU selection, kicks.
- Integration role: kernel/userspace boundary. Tasks with restricted affinity are kept in kernel; unrestricted tasks are pushed to userspace via queue map and dispatched back through another queue.
- Risks: queue maps have fixed depth `4096`; overflow falls back to kernel dispatch. Correctness depends on single userspace scheduler process and coherent updates to `nr_queued` / `nr_scheduled`.
- Study notes: `update_idle()` is important; it wakes the userspace scheduler only when queued/scheduled work remains, preserving responsiveness.
