# Research: sources/bpf-next/kernel/trace/trace_stat.h

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_stat.h`
Purpose: public interface for statistic tracers.

Important symbols/configuration: `struct tracer_stat` defines the provider contract: `name`, `stat_start`, `stat_next`, optional `stat_cmp`, mandatory `stat_show`, optional `stat_release`, optional `stat_headers`; exports `register_stat_tracer()` and `unregister_stat_tracer()`.

Dependencies/integration: consumed by `trace_stat.c` and any tracer that wants a `trace_stat/<name>` file.

Risks: provider callbacks own allocation semantics; if `stat_release` is omitted for heap-backed entries, opens will leak. `cmp_func_t` ordering determines display sort direction.

Study notes: minimal but important API surface; pair with `trace_stat.c` to understand when callbacks run.
