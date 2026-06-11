# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.c`
- Purpose: timerlat auto-analysis engine that correlates timerlat, osnoise, sched, workqueue, and stack events to explain stop-triggering latencies.
- Important symbols/config: singleton context `__timerlat_aa_ctx`, per-CPU `timerlat_aa_data`, handlers for IRQ/thread latency, NMI/IRQ/softirq/thread noise, kernel stack, sched switch, and kworker execution; `timerlat_auto_analysis()` prints the diagnosis.
- Dependencies/integration: consumes trace data through registered `tep` handlers on a dedicated `tool->aa` trace instance; invoked from `timerlat_analyze()` after tracing stops.
- Risks/study notes: global singleton design means one active AA context at a time; several `strncpy()` copies may leave non-NUL-terminated names when source strings are long; destroy path frees data but does not visibly clear the global pointer.
