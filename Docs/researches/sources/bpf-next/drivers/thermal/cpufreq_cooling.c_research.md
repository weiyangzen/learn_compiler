# Research: sources/bpf-next/drivers/thermal/cpufreq_cooling.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/cpufreq_cooling.c`
- Purpose: generic CPU-frequency-based cooling device that maps thermal cooling states to cpufreq limits, optionally with Energy Model power accounting for `power_allocator`.
- Important symbols: `struct cpufreq_cooling_device`, `cpufreq_get_max_state()/get_cur_state()/set_cur_state()`, `__cpufreq_cooling_register()`, `of_cpufreq_cooling_register()`, `freq_qos_request`, and the power helpers guarded by `CONFIG_THERMAL_GOV_POWER_ALLOCATOR`.
- Dependencies/integration: ties thermal cooling devices to cpufreq policies, freq QoS constraints, optionally Energy Model perf domains, and CPU idle/load statistics; OF registration requires a CPU node with `#cooling-cells`.
- Risks/study notes: power estimation is heuristic and based on recent load rather than true unconstrained demand; the non-EM fallback requires a sorted frequency table and rejects unsorted policies; load tracking differs sharply between SMP and !SMP builds.
