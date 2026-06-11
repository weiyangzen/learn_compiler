# Research: sources/bcc/libbpf-tools/klockstat.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/klockstat.h`
Shared accumulation schema for lock profiling. `struct lock_stat` keeps counts, totals, maxima, identifying task IDs/lock pointers, contextual nlmsg/ioctl fields, and comm strings for both acquire and hold phases. `MAX_ENTRIES` and `PERF_MAX_STACK_DEPTH` define both BPF map sizing and user-space expectations when reading stack traces.
