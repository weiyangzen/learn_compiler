# Research: sources/bpf-next/tools/lib/perf/tests/test-evlist.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/tests/test-evlist.c`
Broader integration tests for `perf_evlist`: grouped software counters by CPU/thread, enable/disable behavior, mmap-based tracepoint capture for a child or system-wide CPUs, and multiplexing accuracy/scaling. Dependencies span cpumap/threadmap/evsel/evlist/mmap, tracefs/sysfs lookup, affinity control, and `internal/evsel.h`; risks/study points are privilege/kernel-environment sensitivity, timing-dependent counts, and assumptions about tracepoint availability and system noise.
