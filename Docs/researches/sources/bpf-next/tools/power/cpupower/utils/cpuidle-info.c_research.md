# Research: sources/bpf-next/tools/power/cpupower/utils/cpuidle-info.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpuidle-info.c`
Implements `cpupower idle-info`, exposing general driver/governor info and per-CPU idle state metadata. Important routines are `cpuidle_general_output`, `cpuidle_cpu_output`, and `proc_cpuidle_cpu_output`, which provide either human-oriented or `/proc`-style summaries. It depends on the cpuidle library API, sysfs online-state checks, and CPU bitmask helpers. Integration role is a read-only frontend over kernel cpuidle sysfs state. Risks: `cpuidle_exit(int fail)` ignores its argument and always exits failure, and formatting/typed constants are older-style C rather than hardened interfaces.
