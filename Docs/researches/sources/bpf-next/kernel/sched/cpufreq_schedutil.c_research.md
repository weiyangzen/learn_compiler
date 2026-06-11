# Research: sources/bpf-next/kernel/sched/cpufreq_schedutil.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpufreq_schedutil.c`
- Purpose: implements the `schedutil` cpufreq governor that turns scheduler utilization into frequency or performance-level updates, with fast-switch and deferred-work paths.
- Important symbols: `struct sugov_policy`, `struct sugov_cpu`, frequency decision flow `sugov_should_update_freq()` / `get_next_freq()` / `sugov_update_next_freq()`, IO-wait boost logic, shared-policy path `sugov_update_shared()`, and governor lifecycle `sugov_init/start/stop/limits/exit()`.
- Dependencies/integration: depends on cpufreq core/governor APIs, scheduler utilization sources (`effective_cpu_util()`, `cpu_bw_dl()`, `scx_cpuperf_target()`), irq_work/kthread worker infrastructure, sysfs governor attributes, and optional `adjust_perf` driver support.
- Risks/study notes: behavior is heavily config- and platform-dependent (`CONFIG_NO_HZ_COMMON`, fast switch, frequency invariance, shared policies). Correctness hinges on rate limiting, memory barriers around `limits_changed`, and avoiding stale deferred work during CPU/policy teardown.
