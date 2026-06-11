# Research: sources/bpf-next/tools/power/cpupower/utils/cpupower-info.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpupower-info.c`
Implements `cpupower info`, currently focused on Intel `perf-bias`. Important symbols are the bitfield `params`, the POWER-architecture early reject via `uname`, and `cpupower_intel_get_perf_bias`. Dependencies are shared locale/init helpers, sysfs online-state checking, and x86 capability bits in `cpupower_cpu_info`. Integration role is a small top-level command distinct from cpufreq/cpuidle-specific views. Risks: `if (!params.params) params.params = 0x7;` is odd given only one currently handled bit, suggesting either dead legacy behavior or a latent defaulting bug.
