# Research: sources/bpf-next/kernel/sched/psi.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/psi.c`
Purpose: Pressure Stall Information tracking for CPU, memory, I/O, and optional IRQ pressure, including running averages, procfs reporting, and threshold-trigger polling.

Important symbols/configuration:
- Global gates: `psi_disabled`, `psi_cgroups_enabled`, boot param `psi=`.
- Core state: per-CPU `psi_group_cpu`, `psi_system`, per-CPU seqcounts `psi_seq`.
- Sampling/aggregation: `group_init()`, `get_recent_times()`, `collect_percpu_times()`, `calc_avgs()`, `update_averages()`, `psi_avgs_work()`.
- Task/rq hooks: `psi_task_change()`, `psi_task_switch()`, `psi_account_irqtime()`, `psi_memstall_enter/leave()`.
- Trigger machinery: `psi_trigger_create/destroy/poll()`, `psi_rtpoll_worker()`, `update_triggers()`, sliding window helpers.
- Userspace exposure: `psi_show()`, proc handlers under `/proc/pressure/*`.

Dependencies:
- Scheduler state transitions and rq locking are central; `psi_group_change()` asserts rq lock and updates per-cpu task counters/state masks.
- Uses delayed work for averages and a dedicated kthread/timer path for privileged realtime polling triggers.
- Optional cgroup integration under `CONFIG_CGROUPS`; IRQ path under `CONFIG_IRQ_TIME_ACCOUNTING`.

Integration role:
- Converts task state transitions into wall-clock pressure metrics and triggerable threshold events.
- Hooks into enqueue/dequeue/switch/memstall/cgroup migration paths to keep system and cgroup PSI accurate.

Risks:
- State accounting is intentionally lockless for readers and uses seqcounts; any writer-side inconsistency can surface as underflow/inconsistent-state diagnostics (`psi_bug`).
- Trigger lifecycle is subtle due to RCU, delayed work, per-group kthread creation, and cgroup teardown.
- Aggregation may defer over-period samples instead of clipping silently; this changes when spikes appear in averages.

Study notes:
- The conceptual core is `test_states()` plus `psi_group_change()`: task counters become PSI state bits, then time buckets.
- Distinguish `PSI_AVGS` periodic aggregation from privileged `PSI_POLL` realtime trigger tracking.
