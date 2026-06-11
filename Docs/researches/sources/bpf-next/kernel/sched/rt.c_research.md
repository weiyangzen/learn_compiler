# Research: sources/bpf-next/kernel/sched/rt.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/rt.c`
Purpose: Real-time scheduler class implementation for `SCHED_FIFO` and `SCHED_RR`, including priority queues, SMP push/pull balancing, runtime bandwidth throttling, and RT group scheduling.

Important symbols/configuration:
- Tunables: `sched_rr_timeslice`, `sysctl_sched_rt_period`, `sysctl_sched_rt_runtime`, plus sysctl handlers.
- Core structures/init: `init_rt_rq()`, `init_rt_bandwidth()`, `alloc_rt_sched_group()`, `init_tg_rt_entry()`.
- Enqueue/dequeue/pick: `enqueue_task_rt()`, `dequeue_task_rt()`, `pick_task_rt()`, `set_next_task_rt()`, `put_prev_task_rt()`.
- Runtime accounting/throttling: `update_curr_rt()`, `sched_rt_runtime_exceeded()`, `do_sched_rt_period_timer()`, `balance_runtime()`.
- SMP balancing: `find_lowest_rq()`, `push_rt_task()`, `pull_rt_task()`, overload tracking, optional `RT_PUSH_IPI` path.
- Class registration: `DEFINE_SCHED_CLASS(rt)`.

Dependencies:
- Includes `pelt.h` for RT PELT updates.
- Relies heavily on runqueue/root-domain state (`cpupri`, overload masks/counts, callbacks, stop work, cpufreq util updates).
- Large compile-time splits: `CONFIG_RT_GROUP_SCHED`, `CONFIG_SYSCTL`, `CONFIG_UCLAMP_TASK`, `HAVE_RT_PUSH_IPI`, `CONFIG_SCHED_CORE`, `CONFIG_POSIX_TIMERS`.

Integration role:
- Implements fixed-priority scheduling with per-priority FIFO queues, round-robin slices for `SCHED_RR`, and cross-CPU migration to keep highest-priority RT work running.
- Coordinates bandwidth throttling both globally and per task-group, with admission-style validation for cgroup RT quotas.

Risks:
- Concurrency is intricate: many paths may drop/reacquire rq locks, double-lock runqueues, or schedule stopper work.
- Push/pull behavior interacts with migration-disabled tasks, CPU affinity, heterogenous capacity (`uclamp`), and root-domain overload state.
- Throttling correctness depends on timer/runtime accounting; misconfiguration can starve RT work or leave CPUs indefinitely throttled.

Study notes:
- Useful mental split: local queue management, global SMP balancing, and bandwidth control are three mostly separate subsystems in one file.
- The overload path (`rt_set_overload`, `push_rt_task`, `pull_rt_task`, optional `RT_PUSH_IPI`) is the core SMP scaling logic.
