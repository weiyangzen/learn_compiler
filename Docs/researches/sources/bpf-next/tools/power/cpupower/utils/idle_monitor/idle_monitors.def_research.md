# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.def

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.def`
Compile-time registry list for monitor plugins. On x86 it includes AMD Fam14h, Nehalem, SandyBridge, HaswellExtended, Mperf, and RAPL; `cpuidle_sysfs` is always present. Integration role is as the source of truth included by both declaration and registration code. Study note: adding a new monitor requires wiring it here plus providing a `*_monitor` symbol.
