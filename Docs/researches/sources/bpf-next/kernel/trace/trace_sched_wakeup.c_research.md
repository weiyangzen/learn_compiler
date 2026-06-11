# Research: sources/bpf-next/kernel/trace/trace_sched_wakeup.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_sched_wakeup.c`
Purpose: implements the `wakeup`, `wakeup_rt`, and `wakeup_dl` latency tracers, measuring time from wakeup to actual scheduling and optionally capturing function/graph traces around the critical path.

Important symbols/configuration: global tracer state in `wakeup_trace`, `wakeup_task`, `wakeup_cpu`, `wakeup_prio`, `wakeup_rt`, `wakeup_dl`, `tracing_dl`, protected by `wakeup_lock`; `probe_wakeup()`, `probe_wakeup_sched_switch()`, and `probe_wakeup_migrate_task()` form the scheduler hooks; optional `CONFIG_FUNCTION_TRACER` and `CONFIG_FUNCTION_GRAPH_TRACER` add function/graph tracing support and custom output.

Dependencies/integration: uses scheduler tracepoints, ring-buffer reservation of `TRACE_WAKE`/`TRACE_CTX`, stack tracing, max-latency snapshot infrastructure (`update_max_tr()`), and tracer registration via `register_tracer()` in `init_wakeup_tracer()`.

Risks: heavily dependent on ordering/barriers. `tracer_enabled` and `wakeup_task` use `smp_rmb()/smp_wmb()` to avoid stale cross-CPU observations. Global singleton state plus `wakeup_busy` means only one wakeup-style tracer instance can initialize at a time. Function tracing integration adds recursion/disabled-count complexity.

Study notes: this is a classic latency tracer, not just an event logger. The key path is “record wakeup candidate in `probe_wakeup()`” then “finalize latency if that task gets scheduled in `probe_wakeup_sched_switch()`”.
