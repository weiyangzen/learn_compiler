# Research: sources/bpf-next/kernel/sched/deadline.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/deadline.c`
- Purpose: the main `SCHED_DEADLINE` class implementing EDF plus CBS/GRUB accounting, bandwidth admission control, per-rq deadline trees, migration/push-pull balancing, and deferred deadline servers for fair/ext work.
- Important symbols: bandwidth/accounting helpers (`init_dl_bw()`, `sched_dl_overflow()`, `dl_scaled_delta_exec()`), enqueue/dequeue/update paths (`enqueue_dl_entity()`, `replenish_dl_entity()`, `update_curr_dl_se()`), timers (`dl_task_timer()`, `inactive_task_timer()`, `start_dl_timer()`), migration helpers (`find_later_rq()`, `push_dl_task()`, `pull_dl_task()`), server APIs (`dl_server_*`), and the `DEFINE_SCHED_CLASS(dl)` table.
- Dependencies/integration: deeply tied to root domains, `cpudl` and `cpupri`, cpusets, cpufreq (`cpufreq_update_util()`), hrtimers, schedstats, RT-group bandwidth sharing, and optional features like `CONFIG_SCHED_CORE`, `CONFIG_RT_MUTEXES`, `CONFIG_SCHED_CLASS_EXT`.
- Risks/study notes: this file is dominated by subtle state machines and race handling. Key areas to study carefully are `dl_non_contending` plus inactive timers, deferred-server states, root-domain bandwidth bookkeeping during migration/hotplug, and the distinction between wall-clock deadlines and execution-time accounting.
