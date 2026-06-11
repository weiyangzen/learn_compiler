# Research: sources/bpf-next/tools/sched_ext/scx_flatcg.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_flatcg.c`
Userspace controller and reporter for the flattened-cgroup scheduler. It configures slice length, report interval, FIFO-vs-vtime mode, optional cgroup dumping flag, then loads/attaches and periodically prints CPU utilization plus per-stat deltas derived from the percpu stats map. Dependencies include `/proc/stat`, libbpf, generated skeletons, and `scx_flatcg.h`’s stat index definitions. Study note: `dump_cgrps` is parsed and printed but not visibly used in the provided code, so it may be dead CLI surface in this subset.
