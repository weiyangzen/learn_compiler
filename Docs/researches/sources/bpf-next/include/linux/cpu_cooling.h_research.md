# Research: sources/bpf-next/include/linux/cpu_cooling.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpu_cooling.h`
Thermal integration shim for CPU frequency/idle cooling devices, exposing cpufreq and cpuidle registration entry points when thermal support is enabled. Dependencies are `thermal.h`, OF, and cpufreq/cpuidle types; the main risk is inconsistent disabled-mode behavior (`ERR_PTR(-ENOSYS)` for cpufreq register vs `NULL` for OF register), so callers need to handle both patterns correctly.
