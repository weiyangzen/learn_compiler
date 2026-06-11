# Research: sources/bpf-next/tools/perf/bench/futex.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/futex.h`
- Purpose: small glibc-independent futex wrapper layer plus shared parameter struct for futex benchmarks.
- Important symbols/configuration: `struct bench_futex_parameters` and inline wrappers for wait, wake, PI lock/unlock, cmp-requeue, and requeue-PI operations.
- Dependencies/integration/risks: thin syscall wrappers expose kernel ABI directly; return-value/error conventions are Linux syscall conventions, so call sites must inspect both return and `errno` carefully.
