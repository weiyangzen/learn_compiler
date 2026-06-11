# Research: sources/bpf-next/tools/perf/bench/bench.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/bench.h`
- Purpose: common bench declarations, shared timing globals, format constants, benchmark entrypoints, and a compatibility shim for `pthread_attr_setaffinity_np`.
- Important symbols/configuration: `bench__start/end/runtime`, `bench_format`, `bench_repeat`, benchmark function prototypes, and fallback `MADV_*HUGEPAGE` definitions.
- Dependencies/integration/risks: central ABI for many bench sources; the affinity shim silently turns affinity-setting calls into no-ops on unsupported platforms.
