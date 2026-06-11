# Research: sources/bpf-next/drivers/thermal/cpuidle_cooling.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/cpuidle_cooling.c`
- Purpose: cooling device built on idle injection, representing thermal state as a 0..100% injected-idle ratio.
- Important symbols: `struct cpuidle_cooling_device`, `cpuidle_cooling_runtime()`, `cpuidle_cooling_get_*_state()`, `cpuidle_cooling_set_cur_state()`, `__cpuidle_cooling_register()`, `cpuidle_cooling_register()`.
- Dependencies/integration: depends on `idle_inject`, a cpuidle driver `cpumask`, and child DT nodes named `thermal-idle`; registers cooling devices through `thermal_of_cooling_device_register()`.
- Risks/study notes: runtime is derived from a fixed idle duration and the requested ratio, so behavior is quantized by that base duration; the registration loop stops on first failure, which can leave later CPUs without cooling devices; no unregister companion is visible in this file.
