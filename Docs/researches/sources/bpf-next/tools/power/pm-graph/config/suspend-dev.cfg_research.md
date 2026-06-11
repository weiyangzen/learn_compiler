# Research: sources/bpf-next/tools/power/pm-graph/config/suspend-dev.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/suspend-dev.cfg`
Suspend-to-RAM dev preset, enabling function-call overlays without full callgraph. It is tuned for readable developer timelines with millisecond precision and `mindev: 1`. Integration role is a common interactive debugging preset. Risk: filtering short devices and disabling callgraph can hide root-cause detail for microsecond-scale stalls.
