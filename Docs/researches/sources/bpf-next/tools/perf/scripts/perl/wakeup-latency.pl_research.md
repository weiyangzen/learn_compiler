# Research: sources/bpf-next/tools/perf/scripts/perl/wakeup-latency.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/wakeup-latency.pl`
- Purpose: computes aggregate wakeup latency stats from `sched_wakeup` and `sched_switch`.
- Important symbols: `%last_wakeup`, `trace_begin`, `sched::sched_wakeup`, `sched::sched_switch`, `trace_end`.
- Dependencies: Perl tracing utility libs and scheduler tracepoints.
- Integration role: latency-analysis example built from correlating events across CPUs.
- Risks: only one pending wakeup timestamp per CPU, so overlapping wakeups can overwrite state; min latency initialized to 1s sentinel and printed even if no wakeups occurred.
- Study notes: good illustration of timestamp correlation using shared mutable state.
