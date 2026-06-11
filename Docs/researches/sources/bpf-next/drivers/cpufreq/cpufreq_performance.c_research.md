# Research: sources/bpf-next/drivers/cpufreq/cpufreq_performance.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_performance.c`
- Purpose: trivial governor that always drives policy to `policy->max`.
- Important symbols: `cpufreq_gov_performance_limits()`, `cpufreq_gov_performance`, optional `cpufreq_default_governor()`, optional `cpufreq_fallback_governor()`.
- Dependencies: cpufreq core, `__cpufreq_driver_target()`.
- Integration role: simple strict-target governor used directly or as fallback when dynamic switching is disallowed by a driver.
- Risks: minimal local complexity; behavior depends entirely on core limit handling and driver target implementation.
- Study notes: useful reference for the smallest valid governor implementation.
