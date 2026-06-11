# Research: sources/bpf-next/tools/perf/bench/breakpoint.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/breakpoint.c`
- Purpose: two perf bench workloads around inheritable hardware breakpoints: thread creation/join stress and repeated enable/disable stress.
- Important symbols/configuration: `breakpoint_setup()`, passive/active worker helpers, `bench_breakpoint_thread()`, and `bench_breakpoint_enable()` with parse-options-controlled thread/breakpoint counts.
- Dependencies/integration/risks: directly uses `SYS_perf_event_open` and `PERF_EVENT_IOC_*`; the thread benchmark shares a single `repeat` counter across parallel workers with relaxed atomics, which is intentional load sharing but easy to misread.
