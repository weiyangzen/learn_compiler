# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.h`
Header that converts `idle_monitors.def` into extern declarations. It exposes each monitor object and the `all_monitors[]` array consumed by `cpupower-monitor.c`. Integration role is lightweight preprocessor-based registry plumbing. Risk is mostly maintenance: declaration and implementation names must remain conventionally aligned.
