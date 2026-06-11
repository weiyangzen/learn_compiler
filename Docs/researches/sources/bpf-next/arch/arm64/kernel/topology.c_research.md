# Research: sources/bpf-next/arch/arm64/kernel/topology.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/topology.c`
Purpose: frequency invariance support using AMU counters, plus ACPI CPPC FFH accessors. Important symbols are `arch_max_freq_scale`, `struct amu_cntr_sample`, `freq_inv_set_max_ratio()`, `amu_scale_freq_tick()`, `arch_freq_get_on_cpu()`, `amu_fie_setup()`, the cpufreq notifier/cpuhp callbacks, and under `CONFIG_ACPI_CPPC_LIB`, `cpc_ffh_supported()`/`cpc_read_ffh()`. Dependencies are AMU feature detection, `arch_timer_get_rate()`, cpufreq policies, housekeeping CPU masks, topology frequency-scale APIs, and optional ACPI CPPC register plumbing. Risks: counters must be enabled and monotonic, stale/nohz samples can force `-EAGAIN` or fallback lookup on a related CPU, and errata/unsupported counters are surfaced by returning zero or disabling AMU-based FIE for the policy.
