# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpuidle_sysfs.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpuidle_sysfs.c`
Implements a generic sysfs-backed idle monitor named `Idle_Stats`. It snapshots `cpuidle_state_time()` per CPU/state and computes percentages over elapsed wall-clock time; it also normalizes some driver-specific state names (`NHM-`, `SNB-`, `ATM-`, POWER stop names). Dependencies are the cpuidle API, scheduler `sched_getcpu`, shared timing helpers, and the monitor framework. Integration role is the fallback monitor that works without root or MSR/PCI support. Risks: assumes all CPUs expose the same number of states, uses dynamic allocation sized by runtime `cpu_count`, and percentage quality depends on sysfs time accounting precision.
