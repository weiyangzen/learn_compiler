# Research: sources/bpf-next/kernel/trace/trace_benchmark.h

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_benchmark.h`
- Purpose: declares the `benchmark_event` tracepoint and binds event enable/disable callbacks to the benchmark thread lifecycle.
- Important symbols/configuration: `TRACE_SYSTEM benchmark`; `BENCHMARK_EVENT_STRLEN` fixed at 128; `TRACE_EVENT_FN(benchmark_event, ...)` defines payload fields `str` and `delta`, printer format, and lifecycle callbacks `trace_benchmark_reg` / `trace_benchmark_unreg`.
- Dependencies: standard tracepoint generation machinery via `<linux/tracepoint.h>` and `<trace/define_trace.h>`. It depends on the implementation functions exported by `trace_benchmark.c`.
- Integration role: this header is both the schema for the emitted trace records and the trigger point that starts/stops the benchmark producer when tracing users enable or disable the event.
- Risks and study notes: `memcpy(__entry->str, str, BENCHMARK_EVENT_STRLEN)` copies a fixed-width buffer, so callers must provide a properly terminated or fully initialized string. This file follows the kernel tracepoint “header included twice” pattern, so include ordering matters.
