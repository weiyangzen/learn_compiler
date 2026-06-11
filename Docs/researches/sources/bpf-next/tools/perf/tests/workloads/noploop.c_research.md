# Research: sources/bpf-next/tools/perf/tests/workloads/noploop.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/noploop.c`
Purpose: simplest busy-loop workload, mainly to keep a named thread alive with almost no useful work. Important symbols are `done`, `sighandler`, `pthread_setname_np`, and `noploop`; integration role is a stable target for perf collection where instruction mix should stay trivial. Risk is CPU-burning spin behavior by design.
