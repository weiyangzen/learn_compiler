# Research: sources/bpf-next/tools/lib/perf/tests/test-cpumap.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/tests/test-cpumap.c`
Basic smoke test for CPU-map construction, refcounting, and iteration over online CPUs. It depends on libperf init/logging and the cpumap API; coverage is intentionally shallow, mainly checking that “any CPU” and “online CPUs” constructors work and that iteration does not return `-1` for real CPUs.
