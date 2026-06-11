# Research: sources/bpf-next/tools/power/cpupower/utils/builtin.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/builtin.h`
Pure command-dispatch header for cpupower subcommands. It exposes `cmd_*` entry points used by the main binary for frequency, idle, powercap, monitor, and generic info/set operations. Dependencies are minimal, but signature consistency is important because `cpupower.c` stores these in a function-pointer table. Study note: this file shows the supported CLI surface of this subset.
