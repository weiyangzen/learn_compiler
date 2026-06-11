# Research: sources/bpf-next/arch/s390/kernel/hiperdispatch.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/hiperdispatch.c`
Purpose: implements s390 hiperdispatch policy, dynamically switching CPU core capacities between “all high” and “entitled only” modes based on VM/LPAR steal time.

Important symbols/configuration: `hd_vl_coremask`, `hd_vmvl_cpumask`, `hd_high_capacity_cores`, `hd_entitled_cores`, `hd_online_cores`; policy knobs `hd_steal_threshold`, `hd_delay_factor`, `hd_enabled`; workqueue entry `hd_capacity_work_fn`; default constants `HD_STEAL_THRESHOLD`, `HD_DELAY_FACTOR`, `HD_STEAL_AVG_WEIGHT`; boot enable via `CONFIG_HIPERDISPATCH_ON`.

Dependencies: topology and CPU APIs (`smp_cpu_get_polarization`, `topology_sibling_cpumask`, `smp_set_core_capacity`, `topology_schedule_update`), steal accounting from `kcpustat_cpu(...).cpustat[CPUTIME_STEAL]`, sysctl/sysfs/debugfs/tracepoints.

Integration role: topology update code populates state with `hd_reset_state`/`hd_add_core`; enable/disable hooks schedule or stop delayed work; sysctl `s390/hiperdispatch` controls the feature, sysfs exposes tuning, debugfs exposes time/counter telemetry.

Risks: several metrics use static local state (`prev`, `steal`) and assume serialized call patterns; `hd_capacity_work_fn` and topology update paths rely on `smp_cpu_state_mutex` plus `hd_counter_mutex` for partial serialization, so ordering matters; wrong capacity decisions mainly cause extra `rebuild_sched_domains()` churn rather than obvious corruption.

Study notes: follow the state machine around `hd_enable_hiperdispatch`, `hd_capacity_work_fn`, and `hd_update_capacities`; the policy threshold is intentionally tied to SMT throughput loss assumptions described in the file header.
