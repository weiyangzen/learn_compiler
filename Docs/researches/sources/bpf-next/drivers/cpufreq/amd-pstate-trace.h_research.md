# Research: sources/bpf-next/drivers/cpufreq/amd-pstate-trace.h

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/cpufreq/amd-pstate-trace.h`
Purpose: declares trace events for AMD P-state activity. Important symbols are `TRACE_SYSTEM amd_cpu`, `TRACE_INCLUDE_FILE amd-pstate-trace`, and three `TRACE_EVENT`s: `amd_pstate_perf`, `amd_pstate_epp_perf`, and `amd_pstate_cppc_req2`, each capturing specific performance/EPP/floor-perf transition data. Dependencies are `linux/tracepoint.h`, `linux/trace_events.h`, and inclusion discipline via `TRACE_INCLUDE_PATH`/`define_trace.h`. Integration role: provides structured observability for the AMD P-state driver without embedding logging policy in core code. Risks/study notes: printed fields use fixed-width kernel trace formatting, so downstream tooling should consume event field names rather than parse strings.
