# Research: sources/bpf-next/tools/sched_ext/scx_cpu0.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_cpu0.c`
Userspace harness for `scx_cpu0`, with only verbosity control. It loads/attaches the scheduler, then periodically aggregates the percpu stats map across all possible CPUs and prints `local` vs `cpu0` counts. Integration is straightforward libbpf/skeleton plus a manual percpu map reader. Study note: the stats view is cumulative, so interpretation requires observing deltas over time.
