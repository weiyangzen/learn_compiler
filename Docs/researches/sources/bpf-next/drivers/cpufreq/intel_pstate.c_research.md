# Research: sources/bpf-next/drivers/cpufreq/intel_pstate.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/intel_pstate.c`
- Purpose: Intel-native cpufreq driver implementing both `intel_pstate` active mode and `intel_cpufreq` passive mode, covering legacy PERF_CTL control and newer HWP/HWP-EPP flows.
- Important symbols: `struct cpudata` is the core per-CPU state carrier; `struct pstate_funcs` abstracts model-specific MSR/P-state logic; `global` holds sysfs-tunable global limits; `intel_pstate` and `intel_cpufreq` are the two registered `cpufreq_driver` instances.
- Key logic: active mode samples `APERF/MPERF/TSC` (`intel_pstate_sample()`, `get_target_pstate()`, `intel_pstate_adjust_pstate()`); HWP mode programs `MSR_HWP_REQUEST` with min/max/desired/EPP; passive mode maps target frequencies to pstate/HWP levels (`intel_cpufreq_update_pstate()`).
- Dependencies/configuration: heavy x86 MSR use, cpufreq core, scheduler update-util hooks, ACPI `_PSS/_PPC` and CPPC when enabled, hybrid-capacity and energy-model support under `CONFIG_ENERGY_MODEL`, HWP-notify interrupts, thermal interrupt headers.
- Integration role: central Intel scaling policy driver; also exports sysfs controls such as `status`, `no_turbo`, `min_perf_pct`, `max_perf_pct`, `hwp_dynamic_boost`, and HWP EPP preference attributes.
- Risks: high concurrency complexity around cached HWP request/capability MSRs, update-util callbacks, hotplug/suspend, and hybrid capacity updates; many behavior branches depend on firmware state, CPU feature bits, and ACPI data quality.
- Study notes: follow init flow from `intel_pstate_init()` to driver registration, then compare active-mode `intel_pstate_set_policy()` against passive-mode `intel_cpufreq_target()/fast_switch()/adjust_perf()`. Hybrid-specific code is concentrated around HWP scaling adjustment and scheduler capacity registration.
