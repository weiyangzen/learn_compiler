# Research: sources/bpf-next/drivers/cpufreq/cpufreq_governor.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor.c`
- Purpose: common implementation for demand-based switching governors (DBS family), handling load sampling, scheduler hooks, async work, shared tunables, and governor instance lifetime.
- Important symbols: per-CPU `cpu_dbs`, `struct dbs_data`, `struct policy_dbs_info`, `sampling_rate_store()`, `gov_update_cpu_data()`, `dbs_update()`, `cpufreq_dbs_governor_init/start/stop/limits/exit()`.
- Load path: scheduler `update_util` hooks trigger `dbs_update_util_handler()`, which rate-limits sampling and queues `irq_work` -> workqueue -> governor-specific `gov_dbs_update(policy)`.
- Dependencies: `linux/sched/cpufreq.h` hooks, idle/nice accounting via `get_cpu_idle_time()` and `kcpustat`, governor attribute-set infrastructure, per-policy update mutexes, core helpers like `cpufreq_policy_transition_delay_us()` and `cpufreq_policy_apply_limits()`.
- Integration role: shared substrate for `ondemand` and `conservative`. It centralizes the concurrency rules so individual governors mostly provide tuners and target-selection policy.
- Risks: several ordering comments are essential. `sample_delay_ns`, `last_sample_time`, `work_in_progress`, and `work_count` rely on barriers and atomic protocol; regressions here can cause duplicate work, stale delays, or missed samples on shared policies.
- Study notes: the most important function is `dbs_update()`, which computes max CPU load and special-cases wake-from-idle behavior to avoid underestimating bursty workloads.
