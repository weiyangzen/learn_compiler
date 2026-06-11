# Research: sources/bpf-next/drivers/cpufreq/powernv-trace.h

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernv-trace.h`
- Purpose: tracepoint definition header for `powernv_throttle` events under trace system `power`.
- Important symbols: `TRACE_EVENT(powernv_throttle, ...)` records chip id, reason string, and pmax; the header also sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` for trace generation.
- Integration/study notes: `powernv-cpufreq.c` emits this trace on throttle state changes, so this file is the ABI for ftrace/perf consumers observing firmware-enforced power throttling.
