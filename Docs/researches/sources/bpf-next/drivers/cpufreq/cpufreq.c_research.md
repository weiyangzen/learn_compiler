# Research: sources/bpf-next/drivers/cpufreq/cpufreq.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq.c`
- Purpose: cpufreq core. It owns global driver/governor registration, policy lifecycle, sysfs exposure, frequency transition notification, suspend/resume handling, boost control, hotplug integration, and policy/governor switching.
- Important symbols: `cpufreq_driver`, per-CPU `cpufreq_cpu_data`, `cpufreq_policy_list`, `cpufreq_governor_list`, `cpufreq_register_driver()`, `cpufreq_unregister_driver()`, `cpufreq_set_policy()`, `__cpufreq_driver_target()`, `cpufreq_freq_transition_begin/end()`, `cpufreq_enable_fast_switch()`, `cpufreq_register_notifier()`, `cpufreq_update_policy()`, `cpufreq_boost_trigger_state()`.
- Sysfs/config role: defines global and per-policy attributes like `boost`, `scaling_*`, `cpuinfo_*`, `affected_cpus`, `related_cpus`; uses `kobject`/`sysfs_ops` and dynamically adds driver/freq-table-specific files.
- Dependencies: driver callbacks in `struct cpufreq_driver`, governor callbacks in `struct cpufreq_governor`, freq QoS, CPU hotplug (`cpuhp`), scheduler hooks (`arch_set_freq_scale`, EAS readiness), transition/policy notifier chains, cpufreq stats, thermal cooling, tracepoints.
- Integration role: every driver/governor in this subset plugs into this file. Drivers call `cpufreq_register_driver()`, governors call registration helpers, sysfs writes funnel into `cpufreq_set_policy()` or governor `store_setspeed`, and transition helpers wrap hardware changes for notifier/stats/scheduler updates.
- Risks: heavy concurrency surface. Locking spans `cpufreq_driver_lock`, per-policy `rwsem`, transition spinlock/waitqueue, global governor/fast-switch mutexes; mistakes here can deadlock or race hotplug/suspend. Fast-switch and transition notifiers are mutually constrained. Error unwinding in policy online/offline paths is nontrivial.
- Study notes: follow one end-to-end flow: driver registration -> `cpufreq_online()` -> `cpufreq_policy_online()` -> `cpufreq_init_policy()` -> governor start. Then trace a frequency change through `__cpufreq_driver_target()` and `cpufreq_freq_transition_begin/end()`.
